# syntax=docker/dockerfile:1.7

# ─── deps ────────────────────────────────────────────────────────────────
# Install node_modules once; cached while package.json/lock are unchanged.
FROM node:20-alpine AS deps

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm install

# ─── dev ─────────────────────────────────────────────────────────────────
# Compose target (docker-compose.yml sets `target: dev`): source is
# bind-mounted from the host, node_modules comes from a named volume, and
# compose overrides CMD with `npm run dev -- --host 0.0.0.0`.
FROM node:20-alpine AS dev

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]

# ─── builder ─────────────────────────────────────────────────────────────
# Builds the static SPA bundle (tsc -b && vite build) for the prod stage.
FROM node:20-alpine AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Same-origin API: the prod nginx proxies /api/ to the backend Service, so
# the SPA talks to its own origin. Must be "/" not "" — the axios client
# falls back to http://localhost:8000 when the value is empty/falsy.
ARG VITE_API_URL=/
ENV VITE_API_URL=$VITE_API_URL

RUN npm run build

# ─── prod ────────────────────────────────────────────────────────────────
# nginx serves the bundle and proxies API paths to the backend Service.
# Used by skaffold.yaml (`target: prod`) for the k8s deployment.
FROM nginx:1.27-alpine AS prod

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
