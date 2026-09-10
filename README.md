# kea-dhcp4-minimal

A minimal container image for ISC's `kea-dhcp4` server based on a lightweight
alpine container image that has the `isc-kea-dhcp4` APK package installed.

The container includes a rudimentary configuration file that is meant to be replaced
via volume mapping at this path:

```
/etc/kea/kea-dhcp4.conf
```
