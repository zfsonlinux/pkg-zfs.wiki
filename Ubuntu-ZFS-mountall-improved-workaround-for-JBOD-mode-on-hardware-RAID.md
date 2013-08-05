The [Ubuntu ZFS mountall FAQ](https://github.com/zfsonlinux/pkg-zfs/wiki/Ubuntu-ZFS-mountall-FAQ-and-troubleshooting) _Known Problems_ 
section has a workaround for asynchronous appearance of JBOD hardware (such as mpt2sas) at bootup.  The suggested fix is to add "sleep 60" (adjust to fit your hardware) inside the /etc/init/mountall.conf file.

This fix inspired the improvement of waiting until udev creates the devices (indicating the hardware is online).

Save the following script as e.g. _/root/devicewait_:

> #!/bin/sh

> waitavail() {
>         date +"%D %T Checking devices..."
>         count=0
>         while [ true ]; do
>                 ls /dev/disk/by-id/scsi-* >/dev/null 2>&1 && break
>                 for file in /sys/block/sd* /sys/block/sd*/sd*; do udevadm test $file; done >/dev/null 2>&1
>                 printf "\r%s\r" "$(date +'%D %T Waiting on devices...')"
>                 sleep 1
>                 count=$((count+1))
>                 [ "$count" -gt 60 ] && break
>         done
>         if [ "$count" -gt 60 ]; then
>                 date +"%D %T Gave up checking devices."
>         else
>                 date +"%D %T Done checking devices."
>         fi
> }

> failsafedbus() {
>         sleep 5
>         /sbin/start dbus
>         /sbin/start tty2
> }

> waitavail >/dev/tty1 2>&1
> failsafedbus &
> exit 0

Then modify ./etc/init/mountall.conf. like this:

.
...
/root/devicewait # instead of fixed sleep 60
exec mountall --daemon $force_fsck $fsck_fix
...
.