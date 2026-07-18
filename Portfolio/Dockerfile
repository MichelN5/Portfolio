FROM node:16-alpine AS build

WORKDIR /app

ARG VUE_APP_API_BASE_URL=https://portfoliovue.pythonanywhere.com/
ENV VUE_APP_API_BASE_URL=$VUE_APP_API_BASE_URL

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:1.27-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
