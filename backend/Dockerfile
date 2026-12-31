# syntax=docker/dockerfile:1

##############################
# Stage 1: builder
# Compiles dlib from source and installs all Python dependencies into a venv.
# Build tools (cmake, gcc, boost dev headers) live ONLY here and are NOT
# copied into the final runtime image.
##############################
FROM python:3.11-slim AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    cmake \
    build-essential \
    libboost-all-dev \
    libopenblas-dev \
    liblapack-dev \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Build latest stable dlib from source with BLAS/LAPACK.
# Use 4 parallel build jobs. Install into an isolated venv so the runtime
# image can reuse the exact compiled artifacts without the build toolchain.
# SIMD flags are architecture specific: NEON on arm64 (RPi5), AVX/SSE on
# x86_64. BuildKit exports TARGETARCH for the target platform, so a single
# Dockerfile builds correctly on both the amd64 and the arm64 runner.
ARG TARGETARCH
RUN python -m venv /opt/venv \
    && . /opt/venv/bin/activate \
    && case "${TARGETARCH}" in \
         arm64) DLIB_SIMD="-DUSE_NEON=ON -DUSE_AVX=OFF -DUSE_SSE2=OFF -DUSE_SSE4=OFF -DUSE_AVX2=OFF" ;; \
         *)     DLIB_SIMD="-DUSE_NEON=OFF -DUSE_AVX=ON -DUSE_SSE2=ON -DUSE_SSE4=ON -DUSE_AVX2=ON" ;; \
       esac \
    && CMAKE_ARGS="-DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON -DDLIB_NO_GUI_SUPPORT=ON -DDLIB_USE_BLAS=ON -DDLIB_USE_LAPACK=ON $DLIB_SIMD" \
       CMAKE_BUILD_PARALLEL_LEVEL=4 \
       pip install --no-cache-dir --no-binary dlib dlib

COPY requirements.txt .

# Install remaining Python dependencies
RUN . /opt/venv/bin/activate && pip install --no-cache-dir -r requirements.txt

# Verify that both dlib models are accessible
RUN . /opt/venv/bin/activate && python -c "\
import face_recognition_models; \
import dlib; \
predictor = dlib.shape_predictor(face_recognition_models.pose_predictor_model_location()); \
recognizer = dlib.face_recognition_model_v1(face_recognition_models.face_recognition_model_location()); \
print('Face recognition models verified OK')"

##############################
# Stage 2: runtime
# Minimal image: python runtime + required system libs + the compiled venv.
##############################
FROM python:3.11-slim AS runtime

RUN apt-get update && apt-get install -y --no-install-recommends \
    libgl1 \
    libglib2.0-0 \
    libopenblas0-pthread \
    liblapack3 \
    libgfortran5 \
    wget \
    curl \
    ca-certificates \
    fonts-noto-cjk \
    && rm -rf /var/lib/apt/lists/*

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PATH="/opt/venv/bin:$PATH"

WORKDIR /app

# Copy the compiled Python environment from the builder
COPY --from=builder /opt/venv /opt/venv

COPY download_models.sh /usr/local/bin/download_models.sh
RUN chmod +x /usr/local/bin/download_models.sh

COPY download_fonts.sh /usr/local/bin/download_fonts.sh
RUN chmod +x /usr/local/bin/download_fonts.sh

COPY . .

# Verify manage.py exists
RUN if [ ! -f manage.py ]; then echo "ERROR: manage.py not found" && exit 1; fi
RUN ls -la /app/

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "config.wsgi"]
