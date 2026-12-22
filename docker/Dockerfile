FROM nginx:alpine

ARG APP_VERSION = v1

RUN rm -rf /usr/share/nginx/html/*

COPY app/${APP_VERSION}/ /usr/share/nginx/html/

EXPOSE 80