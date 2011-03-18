These are instructions for recreating the Native ZFS Root Filesystem Demo virtual machine (the "OVA example") that is available at [[http://www.vanadac.com/~dajhorn/projects/zfs/]].  The procedure for a Debian installation is similar but not identical.

**Do not** use this procedure to dual-boot Linux on an existing ZFS filesystem if the boot loader was installed by Solaris.

### System Requirements

  * 64-bit Ubuntu Live CD.
  * AMD64 compatible computer. (ie: x86_64)
  * 8GB disk storage available.
  * 2GB memory minimum.

Computers that have less than 2GB of memory run ZFS slowly.  4GB of memory is recommended for normal performance in basic workloads.  16GB of memory is recommended if you wish to use advanced features like deduplication or compression.


## Step 1: Prepare The Install Environment

1.1 Start the Ubuntu LiveCD and open a terminal at the desktop.

1.2 Input these commands at the terminal prompt:
	$ sudo -i
	# apt-add-repository ppa:dajhorn/zfs
	# apt-get update
	# apt-get install debootstrap ubuntu-zfs

1.3 Check that the ZFS filesystem is installed and available:
	# modprobe zfs
	# dmesg | grep ZFS:
	ZFS: Loaded module v0.6.0.4.rc2, ZFS pool version 28, ZFS filesystem version 5


## Step 2: Disk Partitioning

2.1 Run your favorite disk partitioner, like `gparted` or `cfdisk`.

2.2 Create a small MBR primary partition of at least 8 megabytes.  This is `/dev/sda2` in the OVA example.

2.3 On this first small partition, set `type=BE` and enable the `bootable` flag.

2.4 Create a large partition of at least 4 gigabytes.  This is `/dev/sda1` in the OVA example.

2.5 On this second large partition, set `type=BF` and disable the `bootable` flag.

The partition table in the OVA example looks like this:
	# fdisk -l /dev/sda
	
	Disk /dev/sda: 10.7 GB, 10737418240 bytes
	255 heads, 63 sectors/track, 1305 cylinders
	Units = cylinders of 16065 * 512 = 8225280 bytes
	Sector size (logical/physical): 512 bytes / 512 bytes
	I/O size (minimum/optimal): 512 bytes / 512 bytes
	Disk identifier: 0x00000000
	
	Device Boot      Start         End      Blocks   Id  System
	/dev/sda1               1        1304    10474348+  bf  Solaris
	/dev/sda2   *        1305        1305        8032+  be  Solaris boot

**Warning:** Do not use a GPT partition table for the boot filesystem unless you understand how GRUB starts from an embedded sector list.  The latest experimental GRUB releases have incomplete support for ZFS in a GPT partition.

**Remember:**  Substitute `/dev/sda1` and `/dev/sda2` appropriately below.


## Step 3: Disk Formatting

3.1  Format the small boot partition created by Step 2.2 as a filesystem that has stage1 GRUB support.  The OVA example was created like this:
	# mke2fs -m 0 -L /boot/grub /dev/sda2

3.2  Create the root pool on the larger partition:
	# zpool create rpool /dev/sda1

The pool name is arbitrary.  On systems that can automatically install to ZFS, the root pool is named "rpool" by default.  Note that system recovery is easier if you choose a unique name instead of "rpool".  Anything except "rpool" or "tank" would be a good choice.

**Remember:** Substitute `rpool` appropriately below if you choose a different name.

3.3  Create a "ROOT" filesystem in the root pool:
	# zfs create rpool/ROOT

3.4  Create a descendant filesystem for the Ubuntu system:
	# zfs create rpool/ROOT/ubuntu-1

On Solaris systems, the root filesystem is cloned and the suffix is incremented for major system changes through `pkg image-update` or `beadm`.  It is possible to hook APT to do the same thing, but currently unimplemented.

3.5  Dismount all ZFS filesystems.
	# zfs umount -a

3.6  Set the `mountpoint` property on the root filesystem:
	# zfs set mountpoint=/ rpool/ROOT/ubuntu-1

3.7  Set the `bootfs` property on the root pool.
	# zpool set bootfs=rpool/ROOT/ubuntu-1 rpool

The boot loader uses these two properties to find and start the operating system.  These property names are *not* arbitrary.

3.9  Export the pool:
	# zpool export rpool

Don't skip this step.  The system is put into an inconsistent state if this command fails or if you reboot at this point.


## Step 4:  System Installation

4.1  Import the pool:
	# zpool import -N rpool
The `-N` switch prevents automatic mounting.  The `mountpoint=/` property was set on a filesystem in this pool by Step 3.4, so automatically importing it to a foreign system (the LiveCD environment) now requires the `-N` switch or the `-R` parameter.

4.2  Manually mount the root filesystem through the system helper:
	# mount -t zfs rpool/ROOT/ubuntu-1 /mnt
Do not use the `zfs mount` command here.  Note that "rpool/ROOT/ubuntu-1" means something different than "/rpool/ROOT/ubuntu-1" or "rpool/ROOT/ubuntu-1/".

4.3  Mount the small boot filesystem that was created in step 3.1: 
	# mkdir -p /mnt/boot/grub
	# mount /dev/sda2 /mnt/boot/grub

4.4  Install the minimal system:
	# debootstrap maverick /mnt

The `debootstrap` command leaves the new system in an unconfigured state.  We will only do the minimum amount of configuration necessary in Step 5 to make the new system runnable.  An alternative to using `debootstrap` is to copy the entirety of a working Ubuntu system into the new ZFS root.


## Step 5:  System Configuration

5.1  Copy these files from the LiveCD environment to the new system:
	# cp /etc/apt/sources.list /mnt/etc/apt/
	# cp /etc/hostname /mnt/etc/
	# cp /etc/hosts /mnt/etc/

5.2  The `/mnt/etc/fstab` file should be empty.  Add this line to the `/mnt/etc/fstab` file.
	/dev/sda2  /boot/grub  ext2  defaults  0  1
The Ubuntu desktop installer may add `dev`, `proc`, `sys`, or `tmp` lines to the `/etc/fstab file`, but such entries are not strictly necessary for a modern system.  Add them now if you want them.

5.3  Edit the `/mnt/etc/network/interfaces` file so that it contains something like this:
	# interfaces(5) file used by ifup(8) and ifdown(8)
	auto lo
	iface lo inet loopback
	
	auto eth0
	iface eth0 inet dhcp

Customize this file if the new system is not a DHCP client on the LAN.

5.4  Create the `/mnt/etc/apt/preferences` file and put this into it:
	Package: grub-common
	Pin: version *
	Pin-Priority: -1
	
	Package: grub-pc
	Pin: version *
	Pin-Priority: -1

The `preferences` parser is brittle; extra whitespace can cause APT to fail or ignore the configuration.  The `preferences` file must contain exactly:

  * One empty line between stanzas.
  * Zero whitespace before the first stanza.
  * Zero whitespace after the last stanza.
  * Zero tab characters.
  * Zero comments.

This `preferences` file prevents the installation of the regular GRUB package.  We do a local GRUB installation later.

5.5  Rebind the virtual filesystems from the LiveCD environment to the new system and `chroot` into it:
	# mount --bind /dev  /mnt/dev
	# mount --bind /proc /mnt/proc
	# mount --bind /sys  /mnt/sys
	# chroot /mnt /bin/bash --login

5.6 Install these packages on the new system:
	# apt-get update
	# apt-get install ubuntu-minimal python-software-properties
	# apt-get install linux-image linux-image-generic linux-headers-generic

Remember that we do *not* want the regular GRUB package to be installed when the kernel package is installed.  If the regular GRUB package is installed, then all subsequent `dpkg` actions will result in warnings.  Remove the grub-pc and grub-common packages if they are accidentally installed.

5.7  Install ZFS on the new system:
	# apt-add-repository ppa:dajhorn/zfs
	# apt-get update
	# apt-get install ubuntu-zfs
	# apt-get install zfs-initramfs

5.8  Set a root password on a the new system:
	# passwd root

If instead you want a regular user account and an `/etc/sudoers` configuration like the regular Ubuntu desktop installer does it, then make those changes now.


## Step 6:  GRUB Installation

6.1  Download a pre-built GRUB that has been compiled against the zfs-lib package for Linux:
	# wget http://www.vanadac.com/~dajhorn/projects/zfs/local-grub.tar.bz2

6.2  Unzip the tarball:
	# tar -C / -xjf local-grub.tar.bz2

6.3  Manually install the GRUB platform files:
	# cp /usr/local/grub/i386-pc/* /boot/grub

6.4  Install the boot loader to the MBR like this:
	# grub-install /dev/sda
	Installation finished. No error reported.

Do not reboot the computer until you get exactly that result message.

Remember that `/boot/grub` was mounted in step 4.3, and that the the `*.mod` files must be in a 'stage1' compatible filesystem, which means that they cannot be in a ZFS filesystem.

Obtaining the latest GRUB source code and compiling it against the zfs-lib package for Linux is difficult and beyond the scope of this document.  Right now, the autoconf only checks for the Debian kFreeBSD libraries, but it should be patched to recognize the Linux libraries too.


## Step 7: GRUB Configuration

7.1  Create a `/boot/grub/grub.cfg` file that contains this:
	set timeout=5
	
	menuentry 'Ubuntu, ZFS Root Filesystem' {
	  insmod part_msdos
	  insmod zfsinfo
	  insmod zfs
	  set root=(hd0,1)
	  linux /ROOT/ubuntu-1/@/boot/vmlinuz-2.6.35-27-generic boot=zfs quiet
	  initrd /ROOT/ubuntu-1/@/boot/initrd.img-2.6.35-27-generic
	}
	menuentry 'Ubuntu, ZFS Root Filesystem (recovery mode)' {
	  insmod part_msdos
	  insmod zfsinfo
	  insmod zfs
	  set root=(hd0,1)
	  linux /ROOT/ubuntu-1/@/boot/vmlinuz-2.6.35-27-generic boot=zfs single
	  initrd /ROOT/ubuntu-1/@/boot/initrd.img-2.6.35-27-generic
	}

Remember to substitute `ubuntu-1` for the name of the ZFS filesystem that Step 3.4 created.  Also substitute `vmlinuz-2.6.35-27-generic` for the kernel that is currently installed to the `/boot` directory.

Check that the `grub.cfg` file is in the boot filesystem that Step 3.1 created, not the ZFS root filesystem.

Refer to the GRUB documentation for more information on the `(hd0,1)` syntax, which means "first partition on the first hard disk" and corresponds to the `/dev/sda1` device node.  `(hd0,2)` would be `/dev/sda2`, and `(hd1,1)` would be `/dev/sdb1`.


7.2  Refresh the initrd files:
	# update-initramfs -c -k all

Until the GRUB packages are enhanced to automatically recognize a ZFS root filesystem, you must manually repeat Step 7.1 and Step 7.2 each time a kernel package is installed or updated. 


## Step 8:  Cleanup and First Reboot

8.1  Exit back to the LiveCD environment if you are still in the `chroot` environment.
	# exit

8.2  Run these commands in the LiveCD environment to dismount all filesystems:
	# umount /mnt/boot/grub
	# umount /mnt/dev
	# umount /mnt/proc
	# umount /mnt/sys
	# umount /mnt
	# zpool export rpool

The `zpool export` command must succeed without being forced or the new system will fail to start.

8.3  We're done!
	# reboot


# Troubleshooting

The zfs-initramfs package requires that `boot=zfs` always be on the kernel command line.  If the `boot=zfs` parameter is not set, then the init process skips the ZFS routine entirely.  This behavior is for safety; it makes the casual installation of the zfs-initramfs package unlikely to break a working system.

ZFS properties can be overridden on the the kernel command line with `rpool` and `bootfs` arguments.  For example, at the GRUB prompt:

`linux /ROOT/ubuntu-1/@/boot/vmlinuz-2.6.35-27-generic boot=zfs rpool=AltPool bootfs=AltPool/ROOT/foobar-3`

Note that GRUB does not currently dereference symbolic links in a ZFS filesystem, so you cannot use the  `/vmlinux` or `/initrd.img` symlinks as GRUB command arguments.


# Roadmap

Two things must happen before Debian or Ubuntu installations to a native ZFS filesystem are easy: 

  * Installer Enhancements

    + The Debian kFreeBSD installer already has preliminary support for direct installation to a native ZFS root filesystem that could be added to the Ubuntu alternate installer.

  * GRUB Enhancements

    + The regular GRUB packages in Ubuntu releases prior to 11.04 Natty Narwhal do not recognize zpool version 28 or lack zfs support entirely.  The local GRUB 1.99~rc1 build provided here was taken directly from the upstream bzr head and forcibly linked against zfs-lib.  It should be properly patched and packaged.

    + The `grub-probe` utility must be enhanced to resolve a "zfs" mount point.

    + The `grub-mkconfig` utility and its run-parts must be enhanced to recognize a ZFS root and create the `/boot/grub/grub.cfg` file appropriately.