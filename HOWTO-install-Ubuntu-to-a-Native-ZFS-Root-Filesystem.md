These instructions are for Ubuntu.  The procedure for Debian, Mint, or other distributions in the DEB family is similar but not identical.

**Do not** use this procedure to dual-boot Linux on an existing ZFS filesystem if the boot loader was installed by Solaris because the `beadm` and `bootadm` utilities do not recognize grub2 installations.  See the [dual booting Linux and Solaris with ZFS aware GRUB 0.97](https://github.com/dajhorn/pkg-zfs/wiki/Dual-booting-Linux-and-Solaris-with-ZFS-aware-GRUB-0.97) page.

### System Requirements
  * 64-bit Ubuntu Live CD.  (Not the alternate installer, and not the 32-bit installer!)
  * AMD64 or EMT64 compatible computer. (ie: x86-64)
  * 8GB disk storage available.
  * 2GB memory minimum.

Computers that have less than 2GB of memory run ZFS slowly.  4GB of memory is recommended for normal performance in basic workloads.  16GB of memory is the recommended minimum for deduplication.

### Latest Tested Version
* Ubuntu 12.04.1 Precise Pangolin
* spl-0.6.0.89-rc12
* zfs-0.6.0.89-rc12

**Note:** The necessary GRUB package will not be published for Ubuntu 12.10 Quantal Quetzal. This issue will be revisited for the next release series.

## Step 1: Prepare The Install Environment

1.1 Start the Ubuntu LiveCD and open a terminal at the desktop.

1.2 Input these commands at the terminal prompt:

	$ sudo -i
	# apt-add-repository --yes ppa:zfs-native/daily
	# apt-get update
	# apt-get install debootstrap ubuntu-zfs

1.3 Check that the ZFS filesystem is installed and available:

	# modprobe zfs
	# dmesg | grep ZFS:
	ZFS: Loaded module v0.6.0.89-rc12, ZFS pool version 28, ZFS filesystem version 5


## Step 2: Disk Partitioning

2.1 Run your favorite disk partitioner, like `parted` or `cfdisk`, on the primary storage device.  `/dev/disk/by-id/scsi-SATA_disk1` is the example device used in this document.

2.2 Create a small MBR primary partition of at least 8 megabytes.  `/dev/disk/by-id/scsi-SATA_disk1-part1` is the example boot partition used in this document.

2.3 On this first small partition, set `type=BE` and enable the `bootable` flag.

2.4 Create a large partition of at least 4 gigabytes.  `/dev/disk/by-id/scsi-SATA_disk1-part2` is the example system partition used in this document.

2.5 On this second large partition, set `type=BF` and disable the `bootable` flag.

The partition table should look like this:

	# fdisk -l /dev/disk/by-id/scsi-SATA_disk1
	
	Disk /dev/sda: 10.7 GB, 10737418240 bytes
	255 heads, 63 sectors/track, 1305 cylinders
	Units = cylinders of 16065 * 512 = 8225280 bytes
	Sector size (logical/physical): 512 bytes / 512 bytes
	I/O size (minimum/optimal): 512 bytes / 512 bytes
	Disk identifier: 0x00000000
	
	Device    Boot      Start         End      Blocks   Id  System
	/dev/sda1    *          1           1        8001   be  Solaris boot
	/dev/sda2               2        1305    10474380   bf  Solaris

**Remember:**  Substitute `scsi-SATA_disk1-part1` and `scsi-SATA_disk1-part2` appropriately below.

**Hint:** Are you doing this in a virtual machine?  Is some something in `/dev/disk/by-id` is missing?  Go read the troubleshooting section.

**Note:**  Recent GRUB releases assume that the `/boot/grub/grubenv` file is writable by the stage2 module.  Until GRUB gets a ZFS write enhancement, the GRUB modules should be installed to a separate filesystem in a separate partition that is grub-writable.

**Hint:** If `/boot/grub` is in the ZFS filesystem, then GRUB will fail to boot with this message:  `error: sparse file not allowed`.  If you absolutely want only one filesystem, then remove the call to `recordfail()` in each `grub.cfg` menu stanza, and edit the `/etc/grub.d/10_linux` file to make the change permanent.


## Step 3: Disk Formatting

3.1  Format the small boot partition created by Step 2.2 as a filesystem that has stage1 GRUB support like this:

	# mke2fs -m 0 -L /boot/grub -j /dev/disk/by-id/scsi-SATA_disk1-part1

3.2  Create the root pool on the larger partition:

	# zpool create -o version=28 -o ashift=9 rpool /dev/disk/by-id/scsi-SATA_disk1-part2

Always use the long /dev/disk/by-id/* aliases with ZFS.  Using the /dev/sd* device nodes directly can cause sporadic import failures, especially on systems that have more than one storage pool.

**Warning:** The version of GRUB for Precise does not recognize recent pool revisions or reliably handle 4k block sizes.

**Hint:** `# ls -la /dev/disk/by-id` will list the aliases.

**Hint:** The root pool can be a mirror.  For example, `zpool create rpool mirror /dev/disk/by-id/scsi-SATA_disk1-part2 /dev/disk/by-id/scsi-SATA_disk2-part2`.

The pool name is arbitrary.  On systems that can automatically install to ZFS, the root pool is named "rpool" by default.  Note that system recovery is easier if you choose a unique name instead of "rpool".  Anything except "rpool" or "tank" would be a good choice.

**Remember:** Substitute `rpool` appropriately below if you choose a different name.

3.3  Create a "ROOT" filesystem in the root pool:

	# zfs create rpool/ROOT

3.4  Create a descendant filesystem for the Ubuntu system:

	# zfs create rpool/ROOT/ubuntu-1

On Solaris systems, the root filesystem is cloned and the suffix is incremented for major system changes through `pkg image-update` or `beadm`.  Similar functionality for APT is possible but currently unimplemented.

3.5  Dismount all ZFS filesystems.

	# zfs umount -a

3.6  Set the `mountpoint` property on the root filesystem:

	# zfs set mountpoint=/ rpool/ROOT/ubuntu-1

3.7  Set the `bootfs` property on the root pool.

	# zpool set bootfs=rpool/ROOT/ubuntu-1 rpool

The boot loader uses these two properties to find and start the operating system.  These property names are *not* arbitrary.

**Hint:**  Putting `rpool=MyPool` or `bootfs=MyPool/ROOT/system-1` on the kernel command line overrides the ZFS properties.

3.9  Export the pool:

	# zpool export rpool

Don't skip this step.  The system is put into an inconsistent state if this command fails or if you reboot at this point.


## Step 4:  System Installation

4.1  Import the pool:

	# zpool import -d /dev/disk/by-id -R /mnt rpool

This mounts the new filesystem hierarchy on `/mnt`.

4.2  Mount the small boot filesystem for GRUB that was created in step 3.1: 

	# mkdir -p /mnt/boot/grub
	# mount /dev/disk/by-id/scsi-SATA_disk1-part1 /mnt/boot/grub

4.4  Install the minimal system:

	# debootstrap precise /mnt

The `debootstrap` command leaves the new system in an unconfigured state.  We will only do the minimum amount of configuration necessary in Step 5 to make the new system runnable.  An alternative to using `debootstrap` is to copy the entirety of a working Ubuntu system into the new ZFS root.


## Step 5:  System Configuration

5.1  Copy these files from the LiveCD environment to the new system:

	# cp /etc/hostname /mnt/etc/
	# cp /etc/hosts /mnt/etc/

5.2  The `/mnt/etc/fstab` file should be empty except for a comment.  Add this line to the `/mnt/etc/fstab` file:

	/dev/disk/by-id/scsi-SATA_disk1-part1  /boot/grub  auto  defaults  0  1

The Ubuntu desktop installer may add `dev`, `proc`, `sys`, or `tmp` lines to the `/etc/fstab` file, but such entries are not strictly necessary for a modern system.  Add them now if you want them.

5.3  Edit the `/mnt/etc/network/interfaces` file so that it contains something like this:

	# interfaces(5) file used by ifup(8) and ifdown(8)
	auto lo
	iface lo inet loopback
	
	auto eth0
	iface eth0 inet dhcp

Customize this file if the new system is not a DHCP client on the LAN.

5.4  Rebind the virtual filesystems from the LiveCD environment to the new system and `chroot` into it:

	# mount --bind /dev  /mnt/dev
	# mount --bind /proc /mnt/proc
	# mount --bind /sys  /mnt/sys
	# chroot /mnt /bin/bash --login

5.5 Install PPA support in the chroot environment like this:

	# locale-gen en_US.UTF-8
	# apt-get update
	# apt-get install ubuntu-minimal python-software-properties

Even if you prefer a non-English system language, always ensure that en_US.UTF-8 is available.

5.6  Install ZFS in the chroot environment for the new system:

	# apt-add-repository --yes ppa:zfs-native/daily
	# apt-add-repository --yes ppa:zfs-native/grub
	# apt-get update
	# apt-get install ubuntu-zfs
	# apt-get install zfs-initramfs
	# apt-get dist-upgrade

**Warning:** This is the second time that you must wait for the SPL and ZFS modules to compile.  *Do not* try to skip this step by copying anything from the host environment into the chroot environment.

**Note:** This should install a kernel package and its headers, a patched mountall and dkms packages.  Double-check that you are getting these packages from the PPA if you are deviating from these instructions in any way.

Choose `/dev/disk/by-id/scsi-SATA_disk1` if prompted to install the MBR loader.

Ignore warnings that are caused by the chroot environment like:

* `Can not write log, openpty() failed (/dev/pts not mounted?)`
* `df: Warning: cannot read table of mounted file systems`

5.7  Set a root password on the new system:

	# passwd root

Install the ubuntu-desktop package now or later if you want a full Ubuntu installation.  Note that installing the ubuntu-desktop package starts processes that must be stopped before dismounting the target.

5.8  Optionally create binary packages for doing multiple installations.

If you are doing several installations, then save time by using the `dkms mkdeb` command to create binary ZFS packages:

	: Optionally
	# dkms mkdeb -m spl -v 0.6.0
	# dkms mkdeb -m zfs -v 0.6.0

**Remember:** Substitute `-v 0.6.0` for the versions that are actually installed.  Run `dkms status` for more information.


## Step 6:  GRUB Installation

**Remember:** All of Step 6 depends on Step 5.4 and must happen inside the chroot environment.

6.1  Verify that the ZFS root filesystem is recognized by GRUB:

	# grub-probe /
	zfs

And that the ZFS modules for GRUB are installed:

	# ls /boot/grub/zfs*
	/boot/grub/zfs.mod  /boot/grub/zfsinfo.mod

Otherwise, check the troubleshooting notes for GRUB below.

6.2  Refresh the initrd files:

	# update-initramfs -c -k all
	update-initramfs: Generating /boot/initrd.img-3.2.0-23-generic

6.3  Update the boot configuration file:

	# update-grub
	Generating grub.cfg ...
	Found linux image: /boot/vmlinuz-3.2.0-23-generic
	Found initrd image: /boot/initrd.img-3.2.0-23-generic
	done

Verify that `boot=zfs` appears in the boot configuration file:

	# grep boot=zfs /boot/grub/grub.cfg
	linux /ROOT/ubuntu-1/@/boot/vmlinuz-3.2.0-23-generic root=/dev/sda2 ro boot=zfs $bootfs quiet splash $vt_handoff
	linux /ROOT/ubuntu-1/@/boot/vmlinuz-3.2.0-23-generic root=/dev/sda2 ro single nomodeset boot=zfs $bootfs


6.4  Install the boot loader to the MBR like this:

	# grub-install $(readlink -f /dev/disk/by-id/scsi-SATA_disk1)
	Installation finished. No error reported.

Do not reboot the computer until you get exactly that result message.

**Note:** The readlink is required because recent GRUB releases do not dereference symlinks.


## Step 7:  Cleanup and First Reboot

7.1  Exit from the `chroot` environment back to the LiveCD environment:

	# exit

7.2  Run these commands in the LiveCD environment to dismount all filesystems:

	# umount /mnt/boot/grub
	# umount /mnt/dev
	# umount /mnt/proc
	# umount /mnt/sys
	# zfs umount -a
	# zpool export rpool

The `zpool export` command must succeed without being forced or the new system will fail to start.

7.3  We're done!

	# reboot


# Troubleshooting

## MPT2SAS

Most problem reports for this tutorial involve `mpt2sas` hardware that does slow asynchronous drive initialization, like some IBM M1015 or OEM-branded cards that have been flashed to the reference LSI firmware.

The basic problem is that disks on these controllers are not visible to the Linux kernel until after the regular system is started, and ZoL does not hotplug pool members.  See https://github.com/zfsonlinux/zfs/issues/330.

Most LSI cards are perfectly compatible with ZoL, but there is no known fix if your card has this glitch.  Please use different equipment until the `mpt2sas` incompatibility is diagnosed and fixed, or donate an affected part if you want solution sooner.

## Areca

Systems that require the `arcsas` blob driver should add it to the `/etc/initramfs-tools/modules` file and run `update-initramfs -c -k all`.

Upgrade or downgrade the Areca driver if something like `RIP: 0010:[<ffffffff8101b316>]  [<ffffffff8101b316>] native_read_tsc+0x6/0x20` appears anywhere in kernel log.  ZoL is unstable on systems that emit this error message.


## GRUB Installation

Verify that the PPA for the ZFS enhanced GRUB is installed:

	# apt-add-repository ppa:zfs-native/grub
	# apt-get update

Reinstall the `zfs-grub` package, which is an alias for a patched `grub-common` package:

	# apt-get install --reinstall zfs-grub

Afterwards, this should happen:

	# apt-cache search zfs-grub
	grub-common - GRand Unified Bootloader (common files)
	
	# apt-cache show zfs-grub
	N: Can't select versions from package 'zfs-grub' as it is purely virtual
	N: No packages found
	
	# apt-cache policy grub-common zfs-grub
	grub-common:
	 Installed: 1.99-21ubuntu3+zfs1
	 Candidate: 1.99-21ubuntu3+zfs1
	 Version table:
	*** 1.99-21ubuntu3+zfs1 0
	       900 http://ppa.launchpad.net/zfs-native/grub/ubuntu/precise/main amd64 Packages
	       100 /var/lib/dpkg/status
	    1.99-21ubuntu3 0
	       500 http://us.archive.ubuntu.com/ubuntu/ precise/main amd64 Packages
	zfs-grub:
	 Installed: (none)
	 Candidate: (none)
	 Version table:

If the problem persists, then open a bug report and attach the entire output of those `apt-get` commands.

Packages in the GRUB PPA are compiled against the stable PPA.  Systems that run the daily PPA may experience failures if the ZoL library interface changes.  (This kind of breakage has happened once since ZoL was initially published.)

Note that GRUB does not currently dereference symbolic links in a ZFS filesystem, so you cannot use the  `/vmlinux` or `/initrd.img` symlinks as GRUB command arguments.

## GRUB does not support ZFS Compression

If the `/boot` hierarchy is in ZFS, then that pool should not be compressed.  The grub packages for Ubuntu are usually incapable of loading a kernel image or initrd from a compressed dataset.

## VMware

* Set `disk.EnableUUID = "TRUE"` in the vmx file or vsphere configuration.  Doing this ensures that `/dev/disk` aliases are created in the guest.

## QEMU/KVM/XEN

* In the `/etc/default/grub` file,  enable the `GRUB_TERMINAL=console` line and remove the `splash` option from the `GRUB_CMDLINE_LINUX_DEFAULT` line.  Plymouth can cause boot errors in these virtual environments that are difficult to diagnose.

* Set a unique serial number on each virtual disk.  (eg: `-drive if=none,id=disk1,file=disk1.qcow2,serial=1234567890`)

## Kernel Parameters

The `zfs-initramfs` package requires that `boot=zfs` always be on the kernel command line.  If the `boot=zfs` parameter is not set, then the init process skips the ZFS routine entirely.  This behavior is for safety; it makes the casual installation of the zfs-initramfs package unlikely to break a working system.

ZFS properties can be overridden on the the kernel command line with `rpool` and `bootfs` arguments.  For example, at the GRUB prompt:

`linux /ROOT/ubuntu-1/@/boot/vmlinuz-3.0.0-15-generic boot=zfs rpool=AltPool bootfs=AltPool/ROOT/foobar-3`

## System Recovery

If the system randomly fails to import the root filesystem pool, then do this at the initramfs recovery prompt:

	# zpool export rpool
	: now export all other pools too
	# zpool import -d /dev/disk/by-id -f -N rpool
	: now import all other pools too
	# mount -t zfs -o zfsutil rpool/ROOT/ubuntu-1 /root
	: do not mount any other filesystem
	# cp /etc/zfs/zpool.cache /root/etc/zfs/zpool.cache
	# exit

This refreshes the `/etc/zfs/zpool.cache` file.  The `zpool` command emits spurious error messages regarding missing or corrupt vdevs if the `zpool.cache` file is stale or otherwise incorrect.


# Roadmap

Two things must happen before Debian or Ubuntu installations to a native ZFS filesystem are easy: 

  * Installer Enhancements

    + The Debian kFreeBSD installer already has preliminary support for direct installation to a native ZFS root filesystem that could be added to the Ubuntu alternate installer.

  * GRUB Enhancements (finished)

    + <strike>The regular GRUB packages in Ubuntu releases prior to 11.04 Natty Narwhal do not recognize zpool version 28 or lack zfs support entirely.  The local GRUB 1.99~rc1 build provided here was taken directly from the upstream bzr head and forcibly linked against zfs-lib.  It should be properly patched and packaged.</strike>

    + <strike>The `grub-probe` utility must be enhanced to resolve a "zfs" mount point.</strike>

    + <strike>The `grub-mkconfig` utility and its run-parts must be enhanced to recognize a ZFS root and create the `/boot/grub/grub.cfg` file appropriately.</strike>