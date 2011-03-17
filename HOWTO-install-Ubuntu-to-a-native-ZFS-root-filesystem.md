These are instructions for recreating the Native ZFS root filesystem demo machine at [[http://www.vanadac.com/~dajhorn/projects/zfs/]].  The procedure for a Debian installation is similar.

Do not use this procedure to dual-boot Linux on an existing Solaris system.

## Step 1: Install ZFS

Start the Ubuntu LiveCD environment and open a terminal.  Input these commands:
     $ sudo -i
     # apt-add-repository ppa:dajhorn/zfs
     # apt-get update
     # apt-get install debootstrap ubuntu-zfs

Check that the ZFS filesystem is installed and available:
     # modprobe zfs
     # dmesg | grep ZFS:
     ZFS: Loaded module v0.6.0.4.rc2, ZFS pool version 28, ZFS filesystem version 5
   
## Step 2: Disk Partitioning

Run your favorite disk partitioner, like gparted or cfdisk.

Create a small MBR primary partition of at least 8 megabytes.  Set type BE and the bootable flag.  This is /dev/sda2 in the OVA example.  It will be used to store the grub modules.

Create a larger primary partition for the root pool.  Set type BF.  This is /dev/sda1 in the OVA example.  Most systems need at least 4GB for a comfortable minimal installation.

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

** Warning: Do not use a GPT partition table unless you have a specific reason.  GRUB has incomplete boot support for ZFS in a GPT partition.  **

## Step 3: Disk Formatting

Format the small boot partition using a filesystem that has stage1 GRUB support.  We use ext2 in the OVA example like this:

    # mke2fs -m 0 -L /boot/grub /dev/sda2

Create the root pool on the larger partition.  On systems that can automatically install to ZFS, the root pool is named "rpool" by default.  Note that system recovery is easier if you choose a unique name instead of "rpool".

    # zpool create rpool /dev/sda1

Create a ROOT filesystem in the root pool.  We do this because it is a convention on legacy systems.

    # zfs create rpool/ROOT

Create a root filesystem for the Ubuntu system.

    # zfs create rpool/ROOT/ubuntu-1

Notice how the /rpool/ROOT/ubuntu-1 tree was created in the Live environment.  Dismount all ZFS filesystems.

     # zfs umount -a

The /rpool/ROOT/ubuntu directory should disappear.  Set the mountpoint on the filesystem for the Ubuntu system.

    # zfs set mountpoint=/ rpool/ROOT/ubuntu-1

Set the bootfs property on the root pool.  This informs the boot loader to start the operating system on this ZFS filesystem.

    # zpool set bootfs=rpool/ROOT/ubuntu-1 rpool 

Export the pool.  Don't skip this step.

    # zpool export rpool


## Step 4:  System Installation

Import the pool.  The -N switch is necessary because the root filesystem must not be automatically mounted.

    # zpool import -N rpool

Manually mount the root filesystem.  Do not use the 'zfs mount' command.  Heading and tailing '/' characters on the ZFS filesystem name matter, so be precise.

    # mount -t zfs rpool/ROOT/ubuntu-1 /mnt

Mount the small filesystem for GRUB modules:

    # mkdir -p /mnt/boot/grub
    # mount /dev/sda2 /boot/grub

Install the minimal system:

    # debootstrap maverick /mnt

The debootstrap command leaves the new system in an unconfigured state.  In step 5, we will only do the minimum amount of configuration necessary to make the new system runnable.  An alternative to using debootstrap is to copy the entirety of a working Ubuntu system into the new ZFS root.


## Step 5:  System Configuration

Copy these files from the LiveCD environment to the new system:

    # cp /etc/apt/sources.list /mnt/etc/apt/sources.list
    # cp /etc/hostname /mnt/etc/hostname
    # cp /etc/hosts /mnt/etc/hosts

The /mnt/etc/fstab file should be empty.  Add this line to the /mnt/etc/fstab file.

    /dev/sda2  /boot/grub  ext2  defaults  0  1

The regular Ubuntu installer may add dev, proc, sys, or tmp lines to the /etc/fstab file, but such entries are not strictly necessary.  You can add them if you want them.

Edit the /mnt/etc/network/interfaces file so that it contains something like this:

    # interfaces(5) file used by ifup(8) and ifdown(8)
    auto lo
    iface lo inet loopback
    
    auto eth0
    iface eth0 inet dhcp

You must customize this file if the new system is not a DHCP client.

Create the /mnt/etc/apt/preferences file so that it contains exactly this:
    Package: grub-common
    Pin: version *
    Pin-Priority: -1

    Package: grub-pc
    Pin: version *
    Pin-Priority: -1

The parser for this configuration file is brittle;  extra whitespace can cause APT to ignore it or fail on it.  The apt_preferences file must contain exactly:

 * One empty line between stanzas.
 * Zero whitespace before the first stanza.
 * Zero whitespace after the last stanza.
 * Zero tab characters.
 * Zero comments.

This preferences file blocks the installation of the GRUB package.  We do a local GRUB installation later.  Ubuntu Natty should be the first release with a GRUB package that recognizes ZFS.

Rebind the virtual filesystems from the LiveCD environment to the new system and chroot into it:

    # mount --bind /dev  /mnt/dev
    # mount --bind /proc /mnt/proc
    # mount --bind /sys  /mnt/sys
    # chroot /mnt /bin/bash --login

Install these packages on the new system:

    # apt-get update
    # apt-get install ubuntu-minimal python-software-properties
    # apt-get install linux-image linux-image-generic linux-headers-generic

Remember that we do *not* want the distro GRUB package.  If the GRUB package is installed, then all subsequent dpkg actions will result in warnings.  Remove the grub-pc and grub-common packages if they are accidentally installed.

Install ZFS on the new system:

    # apt-add-repository ppa:dajhorn/zfs
    # apt-get update
    # apt-get install ubuntu-zfs
    # apt-get install zfs-initramfs

Set a root password on a the new system:

    # passwd root


## Step 6:  GRUB Installation

Obtaining the latest GRUB source code and compiling it against the zfs-lib package is difficult and beyond the scope of this document.  Just download and unzip a pre-built version in the chroot like this:

    # wget http://www.vanadac.com/~dajhorn/projects/zfs/local-grub.tar.bz2
    # tar -C / -xjf local-grub.tar.bz2
    # cp -a /usr/local/grub/i386-pc/* /boot/grub

Remember that /boot/grub was mounted in an earlier step.  The dot-mod files must be in a stage1 compatible filesystem, which means that they cannot be in a ZFS filesystem.

Install the boot loader to the MBR like this:

    # grub-install /dev/sda
    Installation finished. No error reported.

Do not reboot the system until you get exactly that result message.

## Step 7: GRUB Configuration

Create a /boot/grub/grub.cfg file that contains this:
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

Substitute **ubuntu-1** for the name of the root filesystem that you created in the earlier step.

Substitute **2.6.35-27-generic** for the kernel version that is actually installed to the new system.

Double-check that the grub.cfg file is in the boot filesystem, not the ZFS root filesystem.

Create the initrd file:

    # update-initramfs -c -k all

## Step 8:  Cleanup and first reboot

If you are still in the chroot, then exit back to the LiveCD environment.
    # exit

Run these commands in the LiveCD environment:
    # umount /mnt/boot/grub
    # umount /mnt/dev
    # umount /mnt/proc
    # umount /mnt/sys
    # umount /mnt
    # zpool export rpool

The zpool export command must succeed without being forced or the new system will fail to start.

We're done!
     # reboot

