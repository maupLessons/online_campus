ARG ALPINE_VERSION=3.24
FROM node:24.23.0-alpine${ALPINE_VERSION} AS dependencies

RUN npm install --global npm@11.21.3

WORKDIR /app

COPY package*.json .npmrc ./

FROM dependencies AS build
RUN npm ci --no-audit

COPY . .

RUN npm run build

FROM dependencies AS production-dependencies
RUN npm ci --omit=dev --no-audit

FROM alpine:${ALPINE_VERSION} AS production

RUN apk add --no-cache libatomic libstdc++ \
    && addgroup -g 1000 node \
    && adduser -u 1000 -G node -s /bin/sh -D node

WORKDIR /app

ENV NODE_ENV=production

COPY --from=dependencies /usr/local/bin/node /usr/local/bin/docker-entrypoint.sh /usr/local/bin/
COPY --from=production-dependencies /app/package.json ./
COPY --from=production-dependencies /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist

RUN mkdir -p uploads

EXPOSE 3000

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["node", "dist/main.js"]
