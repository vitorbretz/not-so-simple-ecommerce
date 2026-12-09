FROM node:26-alpine3.24 AS build

WORKDIR /nsse-frontend

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:1.30.8-alpine

# Atualiza os pacotes do Alpine
RUN apk update && apk upgrade --no-cache

COPY --from=build /nsse-frontend/dist /usr/share/nginx/html

RUN rm /etc/nginx/conf.d/default.conf

COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]