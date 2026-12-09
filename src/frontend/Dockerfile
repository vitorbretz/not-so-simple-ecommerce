FROM node:26-alpine3.24 AS build
WORKDIR /nsse-frontend
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginxinc/nginx-unprivileged:alpine3.24-perl
COPY --from=build /nsse-frontend/dist /usr/share/nginx/html
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
HEALTHCHECK CMD curl -fsS http://localhost:80/ || exit 1
USER nginx
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]