# syntax=docker/dockerfile:1
# Build context is the repository root:  docker build -f apps/api/Dockerfile .
# Base images are pinned by digest (conventions §9); Dependabot (docker ecosystem) proposes updates.

FROM node:26-slim@sha256:abe7e5a82b61a8ef67b315b85497c9e65173387ccf2f4a029248184b8e020be5 AS base
ENV PNPM_HOME=/pnpm
ENV PATH=$PNPM_HOME:$PATH
# Node 25+ no longer bundles corepack. Install exactly the version in package.json#packageManager.
RUN npm install --global pnpm@10.34.9
WORKDIR /repo

FROM base AS build
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm fetch
COPY tsconfig.base.json ./
COPY packages/shared packages/shared
COPY apps/api apps/api
# --ignore-scripts skips the root `prepare` (lefthook needs git); no API dependency needs a build script.
RUN --mount=type=cache,id=pnpm,target=/pnpm/store \
    pnpm install --frozen-lockfile --offline --ignore-scripts --filter "@app/api..."
RUN pnpm --filter "@app/api..." run build \
 && pnpm --filter @app/api deploy --prod --ignore-scripts /out \
 && cp -r apps/api/drizzle /out/drizzle

# Distroless: no shell, no package manager, runs as uid 65532.
FROM gcr.io/distroless/nodejs26-debian13:nonroot@sha256:a84242e747fbb5aaaa0180c273b6f7130ca34b3300082192ef58eea96089eb3c AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=nonroot:nonroot /out ./
USER nonroot
EXPOSE 3000
# The image entrypoint is node; `migrate` runs the same image with CMD ["dist/db/migrate.js"].
CMD ["--enable-source-maps", "dist/server.js"]
