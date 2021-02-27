# Boot Setup?

One question is whether the hardware needs to be set up at boot time. 

`/etc/udev/rules.d/10-network-device.rules`

```
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="dc:a6:32:d5:85:04", NAME="wlan0"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="9c:ef:d5:fc:98:b8", NAME="wlan1"
```

If so, that makes configuration more difficult. Hopefully, it can be done from within a container. However... again, making sure we catch the correct device is going to be the challenge. We can't use the built-in wifi device without some serious gymnastics. (That said, if we can specify the device and build the OS, perhaps we can make sure we use patched drivers, etc. That sounds *hard*, though, so we would rather have an easier pathway that is reliable.)

# 