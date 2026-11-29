FROM node:22-bookworm-slim AS build

WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci
COPY . .

ARG REACT_APP_BACKEND_URL=/api/tasks
RUN NODE_OPTIONS=--openssl-legacy-provider GENERATE_SOURCEMAP=false npm run build

FROM nginx:1.28-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /usr/src/app/build /usr/share/nginx/html

EXPOSE 3000
