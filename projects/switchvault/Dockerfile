# ==============================================================================
# SwitchVault — mirror katalog game Nintendo Switch untuk Jumat.AI
# Arsitektur multi-stage: kode dikunci ke satu commit, runtime Python slim.
# ==============================================================================

# ------------------------------------------------------------------------------
# STAGE 1: Cloner — ambil kode tepat di COMMIT_SHA (40 karakter hex), bukan branch
# ------------------------------------------------------------------------------
FROM alpine/git:latest AS cloner
ARG REPO_URL="https://github.com/trancexe/switchvault.git"
ARG COMMIT_SHA="2bb13c28d764ae68f74c9f92d707f613086790e2"
WORKDIR /source

RUN git init -q . && \
    git remote add origin "${REPO_URL}" && \
    git fetch -q --depth 1 origin "${COMMIT_SHA}" && \
    git checkout -q FETCH_HEAD && \
    test "$(git rev-parse HEAD)" = "${COMMIT_SHA}" && \
    rm -rf .git

# ------------------------------------------------------------------------------
# STAGE 2: Runtime — Python 3.11 + FastAPI/uvicorn, jalan sebagai non-root
# ------------------------------------------------------------------------------
FROM python:3.11-slim AS runner
WORKDIR /app

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    MIRROR_MODE=1 \
    PUBLIC_ORIGIN=https://telegames.bmnrtk-gto.my.id \
    APP_PREFIX=/switchvault

COPY --from=cloner /source /app

RUN pip install --no-cache-dir -r /app/requirements.txt

RUN useradd -m -u 10001 appuser && chown -R appuser:appuser /app
USER appuser

# Hanya internal container — Traefik yang mengekspos lewat PathPrefix /switchvault
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/api/stats', timeout=4).status == 200 else 1)"

CMD ["uvicorn", "server:app", "--host", "0.0.0.0", "--port", "8000", "--proxy-headers", "--forwarded-allow-ips", "*"]
