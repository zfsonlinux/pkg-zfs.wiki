These are instructions for recreating the Native ZFS root filesystem demo machine at [[http://www.vanadac.com/~dajhorn/projects/zfs/]].  The procedure for a Debian installation is similar.

Do not use this procedure to dual-boot Linux on an existing Solaris system.

## Step 1: Install ZFS

Start the LiveCD environment and open a terminal.  Input these commands:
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

Create a larger primary partition for the root pool.  Set type BF.  This is /dev/sda1 in the OVA example.  Most Linux systems need at least 4GB for a minimal install.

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





8.  # 