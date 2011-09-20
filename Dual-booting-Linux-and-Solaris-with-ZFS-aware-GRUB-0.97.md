Current Solaris, OpenSolaris, and OpenIndiana releases install the GRUB 0.97 boot loader (aka "[GRUB Legacy](http://www.gnu.org/software/grub/grub-legacy.en.html)") with [with special downstream ZFS support](http://src.opensolaris.org/source/history/onnv/onnv-gate/usr/src/grub/grub-0.97/).

GRUB 0.97 can be used to start a Linux system from a ZFS root pool or other filesystem, but the GRUB 2.0 package that is usually distributed with Linux cannot start Solaris from a ZFS root pool.


## Example menu.lst Configuration

The GRUB 0.97 configuration file is usually `rpool/boot/grub/menu.lst`.  Consider this example that has stanzas for Ubuntu 11.10 (Oneiric Ocelot), OpenIndiana, and OpenSolaris:

	splashimage /boot/grub/splash.xpm.gz
	foreground 343434
	background F7FbFF
	timeout 30
	default 0
	##
	title ubuntu-1
	findroot (pool_rpool,0,a)
	bootfs rpool/ROOT/ubuntu-1
	kernel /boot/vmlinuz-3.0.0-11-generic boot=zfs bootfs=rpool/ROOT/ubuntu-1
	initrd /boot/initrd.img-3.0.0-11-generic
	#---------- ADDED BY BOOTADM - DO NOT EDIT ----------
	title OpenIndiana Development oi_151a X86
	findroot (pool_rpool,0,a)
	bootfs rpool/ROOT/openindiana
	
	splashimage /boot/solaris.xpm
	foreground FF0000
	background A8A8A8
	kernel$ /platform/i86pc/kernel/$ISADIR/unix -B $ZFS-BOOTFS,console=graphics
	module$ /platform/i86pc/$ISADIR/boot_archive
	#--------------------END BOOTADM---------------------
	title Solaris 11 s10x_90 X86
	findroot (pool_rpool,0,a)
	kernel$ /platform/i86pc/kernel/$ISADIR/unix -B $ZFS-BOOTFS
	module$ /platform/i86pc/$ISADIR/boot_archive
	#============ End of LIBBE entry =============

This file is safe to edit manually, just add a stanza for the Linux installation. 

## Grub Notes

* Use the `kernel` and `initrd` directives for Linux stanzas.  The `kernel$` and `module$` directives, which do variable substitution, are incompatible.

* Use absolute path names in the Linux root filesystem. `kernel /vmlinuz` and `initrd /initrd.img` are incompatible because GRUB 0.97 cannot dereference symlinks in a ZFS filesystem.

* Tab completion at a GRUB 0.97 recovery prompt is currently broken or unimplemented for ZFS.

## Integration Notes

* Linux systems conventionally use different UID and GID ranges than Solaris systems, which will cause file ownership in the Linux environment to mismatch the Solaris environment.  This is an annoyance, but also a security hole.

* It is safe to change the numeric IDs in `/etc/passwd` and `/etc/group` on the Linux system to match the Solaris system, but remember to update the shadow files too.