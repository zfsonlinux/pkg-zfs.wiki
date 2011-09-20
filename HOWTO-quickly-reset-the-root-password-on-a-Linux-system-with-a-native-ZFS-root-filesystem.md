1. Start the computer and hold the left **&lt;shift&gt;** button to get the GRUB boot menu.

1. Select the desired system and push the edit button. (Look for a key legend at the bottom of the screen.)

1. Append `break=init` to the existing **linux** line and save it.

1. Start the system and wait for the **(initramfs) #** recovery prompt.

1. Run `chroot /root /bin/bash` at the recovery prompt. Ignore errors about missing /dev nodes.

1. Run `passwd root` and input the new root password.

1. Run `exit` to return to the recovery prompt.

1. Run `reboot`.

This method is effective on Linux systems that use the initramfs-tools boot stack, like most DEB and RPM distributions.  It is especially useful on systems that override or ignore the `single` kernel parameter, or where the `init=/bin/sh` trick doesn't work.