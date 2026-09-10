# Specify which version of the alpine distribution to use.
ARG ALPINE_VERSION=3.24

# Start with the prerequisite parent image for the selected distribution.
FROM alpine:${ALPINE_VERSION}

# Inherit arguments.
ARG ALPINE_VERSION

# Specify which branch and version of Kea to use.
ARG KEA_MAJOR_VERSION=3
ARG KEA_MINOR_VERSION=2
ARG KEA_APK_KEYFILE=F66DAF918F7CAEB6

# Install the ISC APK public key for this release.
COPY apk/kea-${KEA_MAJOR_VERSION}-${KEA_MINOR_VERSION}/rsa.${KEA_APK_KEYFILE}.key /etc/apk/keys/kea-${KEA_MAJOR_VERSION}-${KEA_MINOR_VERSION}@isc-${KEA_APK_KEYFILE}.rsa.pub

# Install the ISC APK repository for this release.
RUN echo "https://dl.cloudsmith.io/public/isc/kea-${KEA_MAJOR_VERSION}-${KEA_MINOR_VERSION}/alpine/v${ALPINE_VERSION}/main" >> /etc/apk/repositories

# Install the isc-kea-dhcp4 package and create common directories.
RUN apk add --no-cache isc-kea-dhcp4 && mkdir -p /var/run/kea /var/lib/kea /etc/kea

# Copy the default configuration file.
COPY kea-dhcp4.conf /etc/kea/

# Expose the DHCP ports.
EXPOSE 67/udp 67/tcp

# Invoke the kea-dhcp4 process.
CMD ["kea-dhcp4", "-c", "/etc/kea/kea-dhcp4.conf"]
