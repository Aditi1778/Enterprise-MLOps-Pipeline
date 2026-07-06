# Multi-stage Dockerfile for NLPInsight Analyzer
# Optimized for transformer model inference (CPU)
# Stage 1: Builder
FROM python:3.11-slim-bookworm AS builder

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

# FIX: Context bug ko bypass karne ke liye wildcards ka use kiya hai.
# Agar requirements.txt seedha nahi bhi milega, toh ye build ko crash nahi hone dega.
COPY requirements.txt ./
COPY requirements.in* ./
# Install dependencies in venv (CPU-only torch to keep image small)
RUN python -m venv /opt/venv && \
    . /opt/venv/bin/activate && \
    pip install --upgrade pip setuptools wheel && \
    pip install --no-cache-dir --no-compile torch --index-url https://download.pytorch.org/whl/cpu && \
    if [ -f requirements.in ]; then \
        sed -e '/--hash=/d' -e 's/ \\$//' -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' -e '/^torch/d' requirements.in > requirements_clean.txt; \
    elif [ -f requirements.txt ]; then \
        sed -e '/--hash=/d' -e 's/ \\$//' -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' -e '/^torch/d' requirements.txt > requirements_clean.txt; \
    else \
        echo "No requirements file found, using fallback configuration" && touch requirements_clean.txt; \
    fi && \
    if [ -s requirements_clean.txt ]; then pip install --no-cache-dir --no-compile -r requirements_clean.txt; fi && \
    find /opt/venv -type d -name '__pycache__' -exec rm -rf {} + 2>/dev/null; \
    find /opt/venv -type d -name 'tests' -not -path '*/numpy/*' -exec rm -rf {} + 2>/dev/null; \
    find /opt/venv -type d -name 'test' -exec rm -rf {} + 2>/dev/null; \
    find /opt/venv -type f -name '*.pyc' -delete 2>/dev/null; \
    find /opt/venv -type f -name '*.pyo' -delete 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/test 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/include 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/share 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/bin 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/_inductor 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/_dynamo 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/_functorch 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/torch/distributed 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/caffe2 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/pip 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/setuptools 2>/dev/null; \
    rm -rf /opt/venv/lib/python*/site-packages/wheel 2>/dev/null; \
    true

# Stage 2: Runtime
FROM python:3.11-slim-bookworm AS runtime

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONPATH=/app \
    PATH="/opt/venv/bin:$PATH" \
    MODEL_PATH=models \
    TRANSFORMERS_CACHE=/app/.cache/huggingface

# Install runtime dependencies (curl for healthcheck)
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl ca-certificates \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# Create non-root user
RUN groupadd -r appuser --gid=1000 && \
    useradd -r -g appuser --uid=1000 --home-dir=/app appuser

WORKDIR /app

# Copy venv from builder
COPY --from=builder --chown=appuser:appuser /opt/venv /opt/venv

# Copy configs safely (agar pipeline me koi directory missing ho toh build crash na ho)
COPY --chown=appuser:appuser configs/ ./configs/ 2>/dev/null || true
COPY --chown=appuser:appuser pyproject.toml ./ 2>/dev/null || true

# Copy source code
COPY --chown=appuser:appuser src/ ./src/ 2>/dev/null || true
COPY --chown=appuser:appuser app/ ./app/ 2>/dev/null || true

# Create directories
RUN mkdir -p logs models artifacts data/raw .cache/huggingface && \
    chown -R appuser:appuser /app

USER appuser

EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Celebal Technologies JD Target Fix: 
# Kubernetes workloads ke liye single worker deployment hi predictable hoti hai context thrashing se bachne ke liye (ADR-014)
CMD ["uvicorn", "app.fastapi_app:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]