FROM node:24.20.0-alpine3.24 AS build
WORKDIR /opt/app
COPY package.json .
COPY *.js .
RUN npm install



FROM node:24.20.0-alpine3.24
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
WORKDIR /opt/app        
COPY --from=build /opt/app /opt/app
EXPOSE 8080
LABEL maintainer="Narayana Reddy" \
      application="Roboshop" \
      component="cart" \
      environment="dev"
ENV MONGO=true\
    REDIS_HOST=redis\
    CATALOGUE_HOST=catalogue\
    CATALOGUE_PORT=8080
RUN chown -R roboshop:roboshop /opt/app
USER roboshop    
CMD ["node", "server.js"]    