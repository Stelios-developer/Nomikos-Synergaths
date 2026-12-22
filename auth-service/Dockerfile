FROM node:22-alpine@sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400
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
