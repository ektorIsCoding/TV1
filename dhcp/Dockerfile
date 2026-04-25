FROM ubuntu:latest

# Install the DHCP server
RUN apt-get update && apt-get install -y isc-dhcp-server

# Copy the configuration file
COPY dhcpd.conf /etc/dhcp/dhcpd.conf

# Ensure it runs on the default Docker network interface (eth0)
RUN echo 'INTERFACESv4="eth0"' > /etc/default/isc-dhcp-server

# FIX: Create the required leases database file
RUN mkdir -p /var/lib/dhcp && touch /var/lib/dhcp/dhcpd.leases

# Run DHCP daemon in the foreground
CMD ["dhcpd", "-f", "-d", "--no-pid", "eth0"]