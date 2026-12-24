FROM node:26-alpine

RUN apk upgrade --no-cache

ENV NODE_ENV=production
WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force \
 && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx \
           /opt/yarn-* /usr/local/bin/yarn /usr/local/bin/yarnpkg

COPY src ./src

USER node

ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION \
    PORT=3000
EXPOSE 3000

CMD ["node", "src/server.js"]