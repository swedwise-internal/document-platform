# ── Stage 1: build ────────────────────────────────────────────────────────────
FROM docker.io/library/node:22-trixie-slim AS builder
WORKDIR /app
ENV PUPPETEER_SKIP_DOWNLOAD=true

# Chromium needed at build time for Puppeteer (optional, avoids CI download)
RUN apt-get update && apt-get install -y --no-install-recommends \
    chromium \
    && rm -rf /var/lib/apt/lists/*

COPY . .
RUN npm ci

# Generate Prisma client for linux (target platform)
RUN npx prisma generate

ENV NEXT_TELEMETRY_DISABLED=1
ENV PUPPETEER_SKIP_DOWNLOAD=true
# Ensure public/ exists even if the project has none (COPY in runner stage requires it)
RUN mkdir -p public
RUN npm run build

# ── Stage 2: production runtime ───────────────────────────────────────────────
FROM docker.io/library/node:22-trixie-slim AS runner
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    chromium \
    fonts-liberation \
    libgbm1 \
    libnss3 \
    libatk-bridge2.0-0 \
    libgtk-3-0 \
    libxss1 \
    git \
    && rm -rf /var/lib/apt/lists/*

# The runtime is `node server.js`; the package manager ships bundled third-party code (cross-spawn) the app never runs.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
# Point Puppeteer at the system Chromium instead of bundled binary
ENV PUPPETEER_SKIP_DOWNLOAD=true
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
# Chromium flags required in a container (no sandbox)
ENV CHROMIUM_FLAGS="--no-sandbox --disable-setuid-sandbox --disable-dev-shm-usage"

RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

# Standalone server
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

# Prisma query engine binaries (not always traced automatically)
COPY --from=builder --chown=nextjs:nodejs /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=builder --chown=nextjs:nodejs /app/prisma ./prisma
COPY --from=builder --chown=nextjs:nodejs /app/scripts ./scripts

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
