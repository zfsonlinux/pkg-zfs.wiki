These are instructions for recreating the Native ZFS root filesystem demo machine at [[http://www.vanadac.com/~dajhorn/projects/zfs/]].  The procedure for a Debian installation is similar.

Do not use this procedure to dual-boot Linux on an existing Solaris system.

## Step 1: Install ZFS

Start the Ubuntu LiveCD environment and open a terminal.  Input these commands:
     $ sudo -i
     # apt-add-repository ppa:dajhorn/zfs
     # apt-get update
     # apt-get install ubuntu-zfs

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