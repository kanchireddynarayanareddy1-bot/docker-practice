# FROM maven:3.9.11
# WORKDIR /opt/server
# COPY pom.xml .
# COPY src ./src
# RUN mvn clean package
# RUN mv target/shipping-1.0.jar shipping.jar
# ENV CART_ENDPOINT=cart:8080
# ENV DB_HOST=mysql
# CMD ["java","-jar","shipping.jar"]

FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /opt/server
COPY pom.xml .
COPY src ./src
RUN mvn clean package
RUN mv target/shipping-1.0.jar shipping.jar


FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
WORKDIR /opt/server 
COPY --from=builder /opt/server/shipping.jar /opt/server/shipping.jar
EXPOSE 8080
LABEL maintainer="Narayana Reddy" \
      application="Roboshop" \
      component="shipping" \
      environment="dev"
RUN chown -R roboshop:roboshop /opt/server
USER roboshop
ENV CART_ENDPOINT=cart:8080
ENV DB_HOST=mysql
CMD ["java","-jar","shipping.jar"]