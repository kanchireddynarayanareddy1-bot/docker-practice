# FROM node:20
# WORKDIR /opt/app
# COPY package.json .
# COPY *.js .
# RUN npm install
# ENV MONGO=true\
#     MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]   

FROM node:24.20.0-alpine3.24 AS build
WORKDIR /opt/app
COPY package.json .
COPY *.js .
# it may install cache 
RUN npm install


FROM node:24.20.0-alpine3.24
# make to normal user not root user 
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
WORKDIR /opt/app
COPY --from=build /opt/app /opt/app
EXPOSE 8080
LABEL maintainer="Narayana Reddy" \
      application="Roboshop" \
      component="catalogue" \
      environment="dev"
#COPY --from=build --chown=roboshop:roboshop /opt/app /opt/app 
RUN chown -R roboshop:roboshop /opt/app
USER roboshop
ENV MONGO=true\
    MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"] 