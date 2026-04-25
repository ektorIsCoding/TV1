FROM ubuntu:latest
RUN apt-get update && apt-get install -y bind9 bind9utils
COPY named.conf.local /etc/bind/
COPY db.grupo1.local /etc/bind/
EXPOSE 53/udp 53/tcp
CMD ["named", "-g"]