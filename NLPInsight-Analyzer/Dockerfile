# Multi-stage Dockerfile for NLPInsight Analyzer
# Optimized for transformer model inference (CPU)
# Stage 1: Builder
FROM python:3.13-slim-bookworm AS builder

LABEL maintainer="Aditi Goyal <goyaladiti1708@gmail.com>"
LABEL project="NLPInsight-Analyzer"

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /build

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc g++ build-essential \
    && rm -rf /var/lib/apt/lists/*

# Context clear explicit file mapping
COPY requirements.txt ./
COPY requirements.in* ./

# Install dependencies in venv (CPU-only torch to keep image small)
RUN python -m venv /opt/venv && \
    . /opt/venv/bin/activate && \
    pip install --upgrade pip setuptools wheel && \
    pip install --no-cache-dir --no-compile torch --index-url https://download.pytorch.org/whl/cpu && \
    if [ -f requirements.in ]; then \
        sed -e '/--hash=/d' -e 's/ \\$//' -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' -e '/^torch/d' requirements.in > requirements_clean.txt; \
    else \
        sed -e '/--hash=/d' -e 's/ \\$//' -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' -e '/^torch/d' requirements.txt > requirements_clean.txt; \
    fi && \
    pip install --no-cache-dir --no-compile -r requirements_clean.txt && \
    find /opt/venv -type d \( -name "__pycache__" -o -name "tests" -o -name "test" \) -exec rm -rf {} + || true && \
    find /opt/venv -type f \( -name "*.pyc" -o -name "*.pyo" \) -delete || true && \
    rm -rf /opt/venv/lib/python*/site-packages/torch/test \
           /opt/venv/lib/python*/site-packages/torch/include \
           /opt/venv/lib/python*/site-packages/torch/share \
           /opt/venv/lib/python*/site-packages/torch/bin \
           /opt/venv/lib/python*/site-packages/torch/_inductor \
           /opt/venv/lib/python*/site-packages/torch/_dynamo \
           /opt/venv/lib/python*/site-packages/torch/_functorch \
           /opt/venv/lib/python*/site-packages/torch/distributed \
           /opt/venv/lib/python*/site-packages/caffe2 \
           /opt/venv/lib/python*/site-packages/pip \
           /opt/venv/lib/python*/site-packages/setuptools \
           /opt/venv/lib/python*/site-packages/wheel || true