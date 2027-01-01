FROM node:26-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e as build
WORKDIR /app
# renovate: datasource=npm depName=corepack
ARG COREPACK_VERSION=0.37.0
COPY package.json pnpm-lock.yaml ./
RUN npm install --global corepack@$COREPACK_VERSION && corepack enable
RUN pnpm install --frozen-lockfile
COPY postcss.config.js eleventy.config.js .env* ./
COPY src/ ./src
RUN pnpm build

FROM node:26-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e as install
WORKDIR /app
# renovate: datasource=npm depName=corepack
ARG COREPACK_VERSION=0.37.0
COPY package.json pnpm-lock.yaml ./
RUN npm install --global corepack@$COREPACK_VERSION && corepack enable
RUN pnpm install --frozen-lockfile --prod

FROM gcr.io/distroless/nodejs24-debian13@sha256:51e7a46572a894c9c7be64145d557fc3f9ae167d52b86aa9dcf8daea99d06e55
WORKDIR /app
ENV NODE_ENV=production
COPY serve.js ./
COPY --from=build /app/dist ./dist
COPY --from=install /app/node_modules ./node_modules

CMD ["serve.js"]
