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
      component="user" \
      environment="dev"
ENV MONGO=true\
    REDIS_URL='redis://redis:6379'\
    MONGO_URL="mongodb://mongodb:27017/catalogue"
RUN chown -R roboshop:roboshop /opt/app
USER roboshop    
CMD ["node", "server.js"]    