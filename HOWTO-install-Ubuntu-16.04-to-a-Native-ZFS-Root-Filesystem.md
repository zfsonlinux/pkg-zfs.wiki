**in progress**

Ubuntu 14.04 (xenial) has ZFS utilities natively, in "universe" repository.

This should document several strategies. Installing from scratch, installing and then adding devices to be a new root and copying self, ...

# System Requirements

* 64-bit Ubuntu 16.04 boot/install CD/USB/DVD
* 8GB free disk/partition available
* 4GB memory recommended



# Installing ZFS on new machine

Installing zfs first time, from install disk, is not yet documented.


# Post-install device adding, root switch

For this, you'll need Ubuntu 16.04 already installed and running, and new blank devices you want to switch to be root.

To be safe, when describing devices using filenames, you should use /dev/by-id/Protocol-Devicemodelname-Deviceserialnumber names. Inventory what you have and write the names down. In the examples below, we'll use an example disk "ata-ST9999999999_10000000" or ""ata-ST9999999999_02000000"

## Install ZFS packages and activate kernel module.

`$ sudo apt-get install zfsutils-linux zfs-initramfs zfs-dkms`    
`$ sudo modprobe zfs`

## Optionally limit RAM use

**Recommended:** Due to the aggresive way zfs uses memory, I recommend you limit the amount of memory it can claim. This example limits zfs arc size to 1 GB, which in practice should limit overall memory used by zfs between 1-2 GB:

`# cat /etc/modprobe.d/zfs-arc-max.conf `    
`options zfs zfs_arc_max=1073741824`

## Create disk labels and partitions

grub-probe doesn't support whole-disk device pools, so the disks we use in zfs pools must hold a disk label, and partitions in it are the pool devices. [TODO: Check these facts]

AND, a single large partition can be mis-interpreted as whole-disk, so add a little partition at the end to keep the device scanner from finding it. We might as well use that as space to install grub files. [FIXME: Grub files? Sounds fishy.]

As an example, to initialize disk

`$ sudo parted -- /dev/disk/by-id/ata-ST9999999999_10000000 \`    
`mklabel gpt Y \`    
`mkpart zfs zfs 1MiB -8MiB \`    
`mkpart grub zfs -8MiB -0MiB \`    
`toggle 2 bios_grub`
