# OVH-VPS-FIX
# Debian 12 VPS Boot Recovery Guide (Dynamic Linker / Preload Crash Loop)

A comprehensive, step-by-step recovery guide for system administrators and VPS users experiencing boot failures on Debian 12 due to a compromised or corrupted `/etc/ld.so.preload` and dynamic linker (`ld.so`) crash loop.

---

## The Problem

Your Debian 12 VPS fails to boot, or kernel updates (`update-initramfs`) fail catastrophically with errors like:
```text
cp: cannot stat '/usr/lib/x86_64-linux-gnu/libnss_cache.so.2': No such file or directory
E: /usr/share/initramfs-tools/hooks/fsck failed with return 1.
update-initramfs: failed for /boot/initrd.img-x.x.x with 1.
```
Or attempts to run basic commands inside a rescue `chroot` session crash with:
```text
ERROR: ld.so: object '/usr/lib/x86_64-linux-gnu/libnss_cache.so.2' from /etc/ld.so.preload cannot be preloaded (file too short): ignored.
Bus error
```

### Why it happens:
1. **The Preload Block:** A system process or third-party package configure an environmental hook in `/etc/ld.so.preload` pointing to a shared library, commonly `/usr/lib/x86_64-linux-gnu/libnss_cache.so.2`.
2. **The Missing Dependency:** If this preload file gets corrupted, emptied, or deleted during an upgrade, the dynamic linker (`ld.so`) is forced to try loading it before executing *any* standard command.
3. **The Boot Loop:** Because the dependency is missing, core command binaries fail to run. This prevents `update-initramfs` from successfully compiling the boot initrd image, leaving the server completely unbootable when restarted.

---

## Recovery Steps

Follow these exact steps from your hosting provider's **Rescue Mode** to clean up the preloader configuration, satisfy library requirements, and successfully rebuild your boot images.

### 1. Boot into Rescue Mode & Mount the Drive
Activate **Rescue Mode** on your VPS control panel and log in via SSH.

Locate your primary system partition (usually `/dev/sdb1` or `/dev/sda1`) and mount it:
```bash
mount /dev/sdb1 /mnt
```

### 2. Bind Virtual Filesystems
To execute system utilities from your actual installation, bind the necessary kernel filesystems to `/mnt`:
```bash
mount --bind /dev /mnt/dev
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys
mount --bind /run /mnt/run
```

Now, enter your server's `chroot` environment:
```bash
chroot /mnt
```

### 3. Neutralize the Preloader Block
If your dynamic linker is currently crashing with a `Bus error` or throwing `file too short` warnings, empty the preloader configuration file using your shell's built-in redirect. This avoids loading external binaries that might fail during execution:
```bash
> /etc/ld.so.preload
```

Once the file is emptied, safely delete it:
```bash
rm -f /etc/ld.so.preload
```

### 4. Replace the Missing NSS Library
The system configuration files expect `libnss_cache` to be present. Satisfy this compiler requirement by replacing it with a copy of the standard, healthy `libnss_files` library.

First, remove any broken links or empty files:
```bash
rm -f /lib/x86_64-linux-gnu/libnss_cache.so.2 /usr/lib/x86_64-linux-gnu/libnss_cache.so.2
```

Copy the working library:
```bash
cp /lib/x86_64-linux-gnu/libnss_files.so.2 /lib/x86_64-linux-gnu/libnss_cache.so.2
```

Update the dynamic linker cache:
```bash
ldconfig
```
*(Verify that this command runs completely silently without any linker or preload errors.)*

### 5. Rebuild the Initramfs and GRUB
Now that the dynamic linker errors are gone, force-compile the failed kernel image and update your bootloader. *(Adjust the kernel version string to match your system)*:
```bash
# Rebuild the initramfs boot image
update-initramfs -c -k 6.1.0-50-cloud-amd64

# Update the GRUB menu configuration
update-grub
```
Both commands should compile and finish successfully.

### 6. Safely Exit and Unmount
Exit the chroot:
```bash
exit
```

Unmount the filesystems. If any mounts are reported as "busy", use the lazy unmount (`-l`) flag to safely detach them:
```bash
umount -l /mnt/dev
umount -l /mnt/proc
umount -l /mnt/sys
umount -l /mnt/run
umount -l /mnt
```

### 7. Boot to Hard Disk & Update System Packages
1. In your VPS Control Panel, switch the boot setting from **Rescue Mode** back to **Boot from hard disk**.
2. Trigger a reboot.
3. Once back online, SSH into your server and run your package updates to ensure all system libraries are clean and fully synced:
```bash
sudo apt update && sudo apt upgrade -y
```

---

## Contributing & Support
If you encountered variations of this issue or have suggestions to make this recovery guide more resilient, feel free to open a Pull Request or issue!
