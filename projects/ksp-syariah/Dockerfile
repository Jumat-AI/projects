# KSP Syariah (demo, data dummy) — dibangun dari commit yang dikunci, berjalan di /ksp-syariah
FROM alpine/git:latest AS cloner
ARG REPO_URL="https://github.com/perdard-wq/ksp-syariah-demo.git"
ARG COMMIT_SHA="249e191f4b23fd76718e9466d1dfd79899b35382"
WORKDIR /source
RUN git init -q . && \
    git remote add origin "${REPO_URL}" && \
    git fetch -q --depth 1 origin "${COMMIT_SHA}" && \
    git checkout -q FETCH_HEAD && \
    test "$(git rev-parse HEAD)" = "${COMMIT_SHA}" && \
    rm -rf .git

FROM node:22-alpine AS builder
RUN apk add --no-cache openssl
WORKDIR /app
COPY --from=cloner /source /app
ENV NEXT_TELEMETRY_DISABLED=1 \
    CHECKPOINT_DISABLE=1 \
    NEXT_PUBLIC_BASE_PATH=/ksp-syariah \
    NEXT_PUBLIC_DEMO_MODE=1
RUN npm ci --no-audit --no-fund && \
    npx prisma generate && \
    npm run build

FROM node:22-alpine AS runner
RUN apk add --no-cache openssl tzdata
WORKDIR /app
# basePath WAJIB juga ada saat server berjalan: `next start` membaca ulang next.config saat menyala
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    CHECKPOINT_DISABLE=1 \
    NEXT_PUBLIC_BASE_PATH=/ksp-syariah \
    NEXT_PUBLIC_DEMO_MODE=1 \
    TZ=Asia/Jakarta
COPY --from=builder --chown=node:node /app /app
USER node
EXPOSE 3000
CMD ["sh", "scripts/demo-start.sh"]
