# Steps

1. Install the KVM binary as follows:

```
$ sudo curl -L https://github.com/dhiltgen/docker-machine-kvm/releases/download/v0.7.0/docker-machine-driver-kvm -o /usr/local/bin/docker-machine-driver-kvm
```

2. Make the binary executable as follows:

```
$ sudo chmod +x /usr/local/bin/docker-machine-driver-kvm
```
For more information, see the GitHub documentation of the [docker machine KVM driver](https://github.com/dhiltgen/docker-machine-kvm#quick-start-instructions).

3. Install libvirt and qemu-kvm on your system.

```
$ sudo yum install libvirt qemu-kvm
```

4. Add yourself to the libvirt group so that you do not need to use sudo:

```
$ sudo usermod -a -G libvirt <username>
```

5. Update your current session to apply the group change:

```
$ newgrp libvirt
```

6. Start the libvirtd service:

```
$ sudo systemctl start libvirtd
$ sudo systemctl enable libvirtd
```

7. Download the CDK from [Red Hat developers webpage](https://developers.redhat.com/products/cdk/download/) and copy it to the server. Using Filezilla is a easy way to copy files to a remote server. image::images/filezilla.PNG[, link="images/filezilla.PNG]