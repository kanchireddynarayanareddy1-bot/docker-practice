# FROM python:3.9
# WORKDIR /opt/server
# COPY payment.ini .
# COPY *.py .
# COPY requirements.txt .
# RUN pip3 install -r requirements.txt
# ENV CART_HOST=cart\
#     CART_PORT=8080\
#     USER_HOST=user\
#     AMQP_HOST=rabbitmq\
#     AMQP_USER=roboshop\
#     AMQP_PASS=roboshop123
# CMD ["uwsgi","--ini","payment.ini"]

FROM python:3.9.25-alpine3.21 AS builder
WORKDIR /opt/server
COPY payment.ini *.py requirements.txt .
RUN pip3 install --prefix=/install -r requirements.txt


FROM python:3.9.25-alpine3.21
WORKDIR /opt/server
COPY --from=builder /install /opt/local 
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
COPY --chown=roboshop:roboshop payment.ini *.py requirements.txt .
USER roboshop
ENV CART_HOST=cart\
    CART_PORT=8080\
    USER_HOST=user\
    AMQP_HOST=rabbitmq\
    AMQP_USER=roboshop\
    AMQP_PASS=roboshop123
CMD ["uwsgi","--ini","payment.ini"]