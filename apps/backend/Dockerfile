# ---- Build stage ----
FROM node:24.24.0-alpine3.24@sha256:0a86784c21bbebb1d901d01fcfb06659da580c0d7e81a712d93e4fa2fb3a89f0 AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build
RUN NODE_OPTIONS=--max-old-space-size=512 npm test -- --maxWorkers=1 --workerIdleMemoryLimit=200MB

# ---- Production stage ----
FROM node:24.24.0-alpine3.24@sha256:0a86784c21bbebb1d901d01fcfb06659da580c0d7e81a712d93e4fa2fb3a89f0 AS production
WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY --from=builder /app/dist ./dist

EXPOSE 3001

CMD ["node", "dist/main"]
