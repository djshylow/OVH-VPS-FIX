# OVH-VPS-FIX
# Debian 12 VPS Boot Recovery Guide (HestiaCP Exploit Cleanup)

A comprehensive, step-by-step recovery guide for sysadmins and VPS users experiencing boot failures on Debian 12 due to a compromised `ld.so.preload` and dynamic linker crash loop (commonly associated with older HestiaCP exploits).

---

## The Problem

Your Debian 12 VPS fails to boot, or kernel updates (`update-initramfs`) fail catastrophically with errors like:
```text
cp: cannot stat '/usr/lib/x86_64-linux-gnu/libnss_cache.so.2': No such file or directory
E: /usr/share/initramfs-tools/hooks/fsck failed with return 1.
update-initramfs: failed for /boot/initrd.img-x.x.x with 1.
```
Or attempts to run basic commands inside a rescue chroot crash with:
```text
ERROR: ld.so: object '/usr/lib/x86_64-linux-gnu/libnss_cache.so.2' from /etc/ld.so.preload cannot be preloaded (file too short): ignored.
Bus error
```

### Why it happens:
1. **The Exploit:** An attacker gains execution privileges (often targeting unpatched HestiaCP instances) and attempts persistence by setting up an environment hook in `/etc/ld.so.preload` pointing to a malicious binary, usually `/usr/lib/x86_64-linux-gnu/libnss_cache.so.2`.
2. **The Breakage:** During automated cleanups, security scans, or package updates, this binary gets modified, emptied, or deleted. 
3. **The Loop:** Because the dynamic linker (`ld.so`) is forced to load this missing or corrupted library before *any* execution, standard system commands fail. Crucially, `update-initramfs` fails to compile the boot initrd image, leaving the server completely unbootable when rebooted.

---

## Recovery Steps

Follow these exact steps from your hosting provider's **Rescue Mode** to clean up the preloader, satisfy the package requirements, and safely rebuild your boot images.

### 1. Boot into Rescue Mode & Mount the Drive
Activate **Rescue Mode** on your VPS panel (e.g., OVH Control Panel) and log in via SSH.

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

Now, enter the server's chroot environment:
```bash
chroot /mnt
```

### 3. Neutralize the Preloader Hijack
If your dynamic linker is currently crashing with `Bus error` or `file too short`, empty the preloader file using your shell's built-in redirect (this avoids loading external binaries that might fail):
```bash
> /etc/ld.so.preload
```

Once emptied, safely delete it:
```bash
rm -f /etc/ld.so.preload
```

### 4. Replace the Missing NSS Library
The system configuration files expect `libnss_cache` to be present. We will satisfy this compiler requirement by replacing it with a copy of the standard, healthy `libnss_files` library.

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
Now that the dynamic linker errors are gone, force-compile the failed kernel image and update your bootloader. *(Adjust the kernel version string to match yours)*:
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

### 7. Boot to Hard Disk & Update HestiaCP
1. In your VPS Control Panel, switch the boot setting from **Rescue Mode** back to **Boot from hard disk**.
2. Trigger a reboot.
3. Once back online, SSH into your server as root and immediately patch your HestiaCP installation to secure the server:
```bash
sudo su
/usr/local/hestia/bin/v-update-sys-hestia-all
```

---

## Contributing & Support
If you encountered variations of this exploit or have suggestions to make this recovery guide more resilient, feel free to open a Pull Request or issue!
