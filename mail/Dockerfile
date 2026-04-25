FROM ubuntu:latest
ENV DEBIAN_FRONTEND=noninteractive

# Install Postfix, Dovecot, and LDAP plugins
RUN apt-get update && apt-get install -y postfix dovecot-imapd dovecot-ldap supervisor

# Copy our configuration files
COPY main.cf /etc/postfix/main.cf
COPY dovecot.conf /etc/dovecot/dovecot.conf
COPY dovecot-ldap.conf.ext /etc/dovecot/dovecot-ldap.conf.ext
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf

# Create a virtual mail user and directory to store the emails
RUN groupadd -g 5000 vmail && \
    useradd -g vmail -u 5000 vmail -d /var/vmail && \
    mkdir -p /var/vmail && \
    chown -R vmail:vmail /var/vmail

EXPOSE 25 143
CMD ["/usr/bin/supervisord"]