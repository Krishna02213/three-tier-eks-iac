FROM node:22-bookworm-slim

WORKDIR /opt/app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .

USER node
EXPOSE 8080
CMD ["node", "/opt/app/index.js"]
