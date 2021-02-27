# Boot Setup?

One question is whether the hardware needs to be set up at boot time. 

`/etc/udev/rules.d/10-network-device.rules`

```
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="dc:a6:32:d5:85:04", NAME="wlan0"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="9c:ef:d5:fc:98:b8", NAME="wlan1"
```

If so, that makes configuration more difficult. Hopefully, it can be done from within a container. However... again, making sure we catch the correct device is going to be the challenge. We can't use the built-in wifi device without some serious gymnastics. (That said, if we can specify the device and build the OS, perhaps we can make sure we use patched drivers, etc. That sounds *hard*, though, so we would rather have an easier pathway that is reliable.)

# build

# run

```
docker run --rm -it -v $PWD:/howmanypeoplearearound --net=host --name howmanypeoplearearound --privileged howmanypeoplearearound -a wlan1 -s 60
```

This is a dev configuration. By mounting the folder as a volume, a pip install is run on every container run. For production, this will want to be a github pull (from a release tag) baked into the image.

# Tricky

It seems like running in a Docker container is not working nicely for this purpose. It runs fine on the Pi itself, but not in the container. Hm. More experimentation needed. Moving on for the moment.

Perhaps, as part of setup... well, we want to bake things into the image. But, for updates, perhaps we can pip install directly from a repository?

```
https://adamj.eu/tech/2019/03/11/pip-install-from-a-git-repository/
```

Or, we could maintain a PPA. But, if we're just maintaining a few Python executables, then perhaps this is what we do.


