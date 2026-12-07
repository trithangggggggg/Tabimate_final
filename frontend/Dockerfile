FROM node:24-alpine AS build
WORKDIR /workspace
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:stable-alpine
COPY --from=build /workspace/dist/ /usr/share/nginx/html/
COPY default.conf /etc/nginx/conf.d/default.conf
USER 101
EXPOSE 8080
