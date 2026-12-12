FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
ENV NODE_OPTIONS=--dns-result-order=ipv4first
RUN npm config set fetch-retries 6 \
 && npm config set fetch-retry-mintimeout 20000 \
 && npm config set fetch-retry-maxtimeout 120000 \
 && npm config set fetch-timeout 300000
RUN npm ci
COPY . .
RUN grep -rl 'http://localhost:8080' src | xargs -r sed -i 's#http://localhost:8080#/api#g'
RUN npm run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
