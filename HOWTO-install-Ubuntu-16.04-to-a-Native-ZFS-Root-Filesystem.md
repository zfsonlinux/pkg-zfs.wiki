**in progress**

# System Requirements

* 64-bit Ubuntu 16.04 boot/install CD/USB/DVD, full installer not netboot or alternative
* 8GB free disk/partition available
* 4GB memory recommended

Ubuntu 16.04 (xenial) has ZFS utilities natively, in "universe" repository.

# Strategy

I can imagine two possible users here: People who wish to migrate existing disks to ZFS; and installs on new machines. We'll call them the migrating path and the fresh-install path.

In both, you'll need to have blank devices you will want to use.

In the fresh install path, you will start the installer, get to the point you are asked to prepare your disks, and hop out to a shell to get things ready.

In the migrating path, you'll need to keep something holding your data while you prepare disks. That might mean adding disks and formatting them to be ZFS and then copying old data onto it, or it might mean making a backup, trashing everything and restoring onto the new filesystem.

To be safe, when describing devices using filenames, you should use /dev/by-id/Protocol-Devicemodelname-Deviceserialnumber names. Inventory what you have and write the names down. In the examples below, we'll use an example disk "ata-ST9999999999_10000000" and another disk ""ata-ST9999999999_02000000"

## Install ZFS packages and activate kernel module.

If you're installing fresh off of 16.04 media, it probably already comes with zfs tools. You can skip this section. (If your install medium doesn't have zfs utilities, you might have to add "universe" to the repository list in /etc/apt/sources.list, "deb http://us.archive.ubuntu.com/ubuntu/ xenial universe" and run "apt-get update" first.)

```
$ sudo apt-get install zfsutils-linux zfs-initramfs zfs-dkms zfs-zed
$ sudo modprobe zfs
```

## Create disk labels and partitions

This section is for disks you want to erase completely and make into ZFS pool members.

grub-probe doesn't support whole-disk device pools [TODO: Check these facts], so the disks we use in zfs pools must hold a disk label, and the partitions in it are pool devices instead. 

AND, a single large partition can be mis-interpreted as whole-disk [TODO: Check these facts], so add a little partition at the end to keep the device scanner from finding it. We might as well use that as an [EFI system partition](https://en.wikipedia.org/wiki/EFI_System_partition). [TODO: Does ZFS handle EFI system data already, without this?]

As an example, to initialize a disk (using disk id because it's safer to use descriptions than arbitrary floating letters like sd-a, b, c):

```
$ sudo parted -- /dev/disk/by-id/ata-ST9999999999_10000000 \
mklabel gpt Y \
mkpart zfs zfs 0% -512MB \
mkpart efi fat32 -512MB 100% \
set 2 boot on
```

That's "set the partition format to be GPT, make partition 1 take all but the last 512MB of the disk, and use the last part to keep grub probe from doing the wrong thing and as a place EFI system files can be stored on UEFI machines". 

Do that again for other disks you want to erase and join the ZFS pool.

## Create the pool

Hereafter we'll assume a pool name of "alexandria", after the famous library, in the examples, but you can use anything you wish. It's a proper name, and you get to decide what to call this group of storage devices.

Also, this uses the "raidz" organizing type for its new virtual device. Read the "zpool" man page for what the different virtual device types are. **This is up to you.** Don't just follow this example. Know what organization you want to have with your devices and fill in the pieces here. You can also add devices later.

The bootloader grub doesn't support all of ZFS feature settings so we have to limit the ones we use when creating our pool. Note the "-o" options below.

```
$ sudo zpool create -d \
-o feature@async_destroy=enabled \
-o feature@empty_bpobj=enabled \
-o feature@lz4_compress=enabled \
-o ashift=12 \
-o autoexpand=on \
-O compression=lz4 \
alexandria \
raidz /dev/disk/by-id/ata-ST9999999999_10000000-part1 /dev/disk/by-id/ata-ST9999999999_02000000-part1

$ sudo zpool export alexandria     # important step!

$ sudo zpool import -d /dev/disk/by-id alexandria

$ sudo zpool status -v alexandria
  pool: alexandria
 state: ONLINE
status: Some supported features are not enabled on the pool. The pool can
	still be used, but some features are unavailable.
action: Enable all features using 'zpool upgrade'. Once this is done,
	the pool may no longer be accessible by software that does not support
	the features. See zpool-features(5) for details.
  scan: none requested
config:

	NAME                                 STATE     READ WRITE CKSUM
	alexandria                           ONLINE       0     0     0
	  raidz2-0                           ONLINE       0     0     0
	    ata-ST9999999999_10000000-part1  ONLINE       0     0     0
	    ata-ST9999999999_02000000-part1  ONLINE       0     0     0

errors: No known data errors
```

## Create the root filesystem

Assuming pool name "alexandria"...

`$ sudo zfs create alexandria/root`

## Copy data from old root to new

If you're installing fresh, you can skip this section.

Assuming pool name "alexandria"...

```
$ sudo mkdir /tmp/oldroot
$ sudo mount --bind / !$
$ sudo rsync -avPX /tmp/oldroot/. /alexandria/root/.
```

## Clean up fstab and prepare grub

Assuming pool name "alexandria"...

Remove the root mount lines from /alexandria/root/etc/fstab

In /alexandria/root/etc/default/grub, add "boot" "rpool" and "bootfs" variables to GRUB_CMDLINE_LINUX .

`GRUB_CMDLINE_LINUX="boot=zfs rpool=alexandria bootfs=alexandria/root"`

Then, install grub.

```
$ for d in proc sys dev; do sudo mount --bind /$d /alexandria/root/$d; done
$ sudo chroot /alexandria/root/
# update-grub
```

# Finish installation

Migrating path users, skip this section.

If you're in the install-fresh path, you will need to signal the advanced settings where you will be mounting the zfs device. Don't format it. ZFS carries its own formatting and you should leave it alone. [TODO: verify ubiquity will recognize zfs devices as mountable and ready for install]

Then, continue the install.