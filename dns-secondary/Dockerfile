FROM ubuntu:latest

# Install Bind9
RUN apt-get update && apt-get install -y bind9 bind9utils

# Copy our custom configuration
COPY named.conf.local /etc/bind/

# Create necessary directories and fix permissions for the 'bind' user
RUN mkdir -p /var/cache/bind /var/run/named /var/lib/bind && \
    chown -R bind:bind /etc/bind /var/cache/bind /var/run/named /var/lib/bind

EXPOSE 53/udp 53/tcp

# Run named in the foreground (-g) as the 'bind' user (-u bind)
CMD ["named", "-g", "-u", "bind"]