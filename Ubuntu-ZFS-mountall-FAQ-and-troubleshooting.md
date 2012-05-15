The [Ubuntu PPA for ZoL](https://launchpad.net/~zfs-native/+archive/stable) has an enhanced `/sbin/mountall` that recognizes ZFS and can mount ZFS at system start.

# 1.0  Installation

## 1.1 Installing the `mountall` package

Enable the PPA and install the `ubuntu-zfs` package.  Do not do anything else.

The `ubuntu-zfs` package installs a pin file that is required to keep the right `mountall` package installed.

## 1.2 Verifying the `mountall` package

Run `apt-cache policy mountall` to check that the PPA is the preferred archive for the `mountall` package.  The installed package should have "zfs" in the version string and there should be a line that begins with `900` in the output.

```
$ apt-cache policy mountall
mountall:
  Installed: 2.36-zfs1
  Candidate: 2.36-zfs1
  Version table:
 *** 2.36-zfs1 0
        900 http://ppa.launchpad.net/zfs-native/daily/ubuntu/ precise/main amd64 Packages
        100 /var/lib/dpkg/status
     2.36 0
        500 http://us.archive.ubuntu.com/ubuntu/ precise/main amd64 Packages
```

Also check that the `/sbin/mountall` binary has a `parse_zfs_list` function:

```
$ grep parse_zfs_list /sbin/mountall
Binary file /sbin/mountall matches
```

# 2.0 Usage

## 2.1 Mount Points

By default, the `mountpoint` filesystem property determines mount points.  For example:

```
# zfs get mountpoint tank/media
NAME           PROPERTY    VALUE           SOURCE
tank/media     mountpoint  /tank/media     default

# zfs get mountpoint tank/home
NAME           PROPERTY    VALUE           SOURCE
tank/home      mountpoint  /home           local
```

Set the property to change the mount point:

```
# zfs set mountpoint=/export/media tank/media
```

## 2.2 /etc/fstab

Most systems should use the `mountpoint` filesystem property, but the `/etc/fstab` file can still be used as an alternative.  The `mountpoint` property must be set to `legacy` on each filesystem before it is added to the `/etc/fstab` file like this:

```
# zfs set mountpoint=legacy tank/media
```

The filesystem name in the `/etc/fstab` must not have a leading slash character:

```
tank/media  /export/media  zfs  defaults  0  0
```

# 3.0  Mistakes

* **Do not** put the ZFS driver in the initrd.
* **Do not** export pools at reboot or shutdown.
* **Do not** set `ZFS_MOUNTALL=y` in the `/etc/default/zfs` file.
* **Do not** install the `mountall` package on a vanilla Debian system.
* **Do not** put a `zfs` line in the `/etc/modules` file or otherwise load it early.
* **Do not** delete the `/etc/hostid` file. It must exist.

And

* **Never** manually compile ZoL and run `make install` on a system that is using the PPA.  A local installation is incompatible with a managed installation.

Things should *just work* if the `mountall` package for ZoL is installed from the PPA.  Please send a bug report otherwise.

# 4.0 Known Problems

## 4.1  `/tmp` and other upstart overrides

## 4.2  Read-only Mounts

## 4.3  JBOD mode on hardware RAID implementations

# 5.0  Troubleshooting

* `mountall --verbose`

* `mountall --debug`