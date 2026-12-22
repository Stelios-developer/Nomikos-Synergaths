FROM node:24-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f
# The base image can lag behind Alpine security fixes for these packages.
RUN apk upgrade --no-cache busybox busybox-binsh ssl_client
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev && npm uninstall --global npm
COPY src ./src
USER node
ENV NODE_ENV=production APP_ENV=production AUTH_HOST=0.0.0.0
EXPOSE 3001
CMD ["node", "--import", "tsx", "src/server.ts"]
