FROM ghcr.io/pnpm/pnpm:12@sha256:c1e1c5314d3d41c540c138073b33094f482ebbff3e8b6f80e3ad62157664377c AS base

# The build output is platform independent (bundled JS + static assets), so pin the builder to the
# native build platform. Cross-platform builds then only emulate the much cheaper runner stage.
FROM --platform=$BUILDPLATFORM base AS builder

ENV NEXT_TELEMETRY_DISABLED=1

WORKDIR /app

# don't copy code for better caching
COPY .npmrc package.json pnpm-workspace.yaml pnpm-lock.yaml ./
COPY apps/preview-web/package.json ./apps/preview-web/
COPY packages/dynamic-markdown/package.json ./packages/dynamic-markdown/
COPY packages/document-templates/package.json ./packages/document-templates/
COPY packages/shared-types/package.json ./packages/shared-types/
COPY packages/config-typescript/package.json ./packages/config-typescript/
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile --filter preview-web...

COPY apps/preview-web ./apps/preview-web
COPY packages/ ./packages
# Optional build secret keeps Server Action IDs stable across deploys; falls back to a random key locally.
RUN --mount=type=secret,id=NEXT_SERVER_ACTIONS_ENCRYPTION_KEY \
    if [ -s /run/secrets/NEXT_SERVER_ACTIONS_ENCRYPTION_KEY ]; then \
      export NEXT_SERVER_ACTIONS_ENCRYPTION_KEY="$(cat /run/secrets/NEXT_SERVER_ACTIONS_ENCRYPTION_KEY)"; \
    fi && \
    pnpm --filter preview-web build


# Production image, copy all the files and run next
FROM node:26-alpine@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e AS runner

ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production

# Upgrade base packages to pick up security fixes and remove bundled npm/npx (unused at runtime).
RUN apk upgrade --no-cache \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

WORKDIR /app

# Set the correct permission for prerender cache
RUN mkdir .next && chown 1069:1069 .next

# https://nextjs.org/docs/app/api-reference/config/next-config-js/output
COPY --from=builder --chown=1069:1069 /app/apps/preview-web/.next/standalone /app

# workaround for rar mappestruktur
COPY --from=builder --chown=1069:1069 /app/apps/preview-web/.next/static ./apps/preview-web/.next/static
COPY --from=builder --chown=1069:1069 /app/apps/preview-web/public ./apps/preview-web/public
WORKDIR /app/apps/preview-web

# Match the UID and GID enforced by Nais when running this image elsewhere.
USER 1069:1069

EXPOSE 3000
ENV PORT=3000
# Use Node's built-in fetch so the image needs no curl/wget (avoids extra package maintenance and CVEs)
HEALTHCHECK CMD ["node", "-e", "fetch('http://localhost:3000/api/health').then((r) => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]

# server.js is created by next build from the standalone output
# https://nextjs.org/docs/pages/api-reference/next-config-js/output
ENV HOSTNAME="0.0.0.0"
CMD ["node", "server.js"]
