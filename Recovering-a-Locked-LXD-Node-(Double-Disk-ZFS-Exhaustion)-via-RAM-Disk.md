This covers the recovery process when **both** the host OS and the LXD ZFS storage pool reach 100% capacity. In this state, the ZFS pool becomes `SUSPENDED`, and the host cannot install `zfsutils-linux` to fix it.

## 1. Add some breathing room (Host OS)
When the host is at 100%, many commands will fail. First, reclaim the 5% of blocks usually reserved for the root user on ext4 filesystems.

```bash
# Reclaim reserved blocks (changes 5% reserve to 1%)
sudo tune2fs -m 1 /dev/sda2

# Clean up host-level clutter if appropriate (adapt to scenario)
sudo journalctl --vacuum-size=10M
sudo rm -f /var/cache/apt/archives/*.deb
```

## 2. The RAM Disk Environment
Since we cannot install packages to the full disk, we download and execute ZFS tools entirely from memory (`tmpfs`).

### Create and Prep the RAM Disk
```bash
sudo mkdir -p /mnt/ramdisk
sudo mount -t tmpfs -o size=4G tmpfs /mnt/ramdisk
cd /mnt/ramdisk

# Download ZFS tools and dependencies to RAM
sudo apt-get download zfsutils-linux $(apt-cache depends zfsutils-linux | grep -E 'libnvpair|libuutil|libzfs|libzpool' | awk '{print $2}')

# Extract binaries
mkdir -p /mnt/ramdisk/zfs_env
for pkg in *.deb; do dpkg -x "$pkg" /mnt/ramdisk/zfs_env/; done
```

### Set up recovery aliases
```bash
export ZFS_LIBS="/mnt/ramdisk/zfs_env/lib/x86_64-linux-gnu:/mnt/ramdisk/zfs_env/usr/lib/x86_64-linux-gnu"

zpool_ram() { sudo LD_LIBRARY_PATH=$ZFS_LIBS /mnt/ramdisk/zfs_env/sbin/zpool "$@"; }
zfs_ram() { sudo LD_LIBRARY_PATH=$ZFS_LIBS /mnt/ramdisk/zfs_env/sbin/zfs "$@"; }
```

## 3. ZFS pool recovery
### Import and Clear Suspension
```bash
# Kill LXD to release locks on the .img file
sudo snap stop lxd
sudo pkill -9 -f lxd

# Import the pool using the loopback device path
zpool_ram import -d /var/snap/lxd/common/lxd/disks/ default
zpool_ram clear default
zfs_ram mount -a
```

### Clean up Container Data
Mount the specific container's dataset to delete the actual culprits (e.g., large AI models, logs).
```bash
sudo mkdir -p /mnt/ramdisk/rescue
sudo LD_LIBRARY_PATH=$ZFS_LIBS /mnt/ramdisk/zfs_env/sbin/mount.zfs default/containers/[MY_CONTAINER] /mnt/ramdisk/rescue

# Navigate and delete (Example: HuggingFace cache)
cd /mnt/ramdisk/rescue/rootfs/home/peter/.cache/huggingface/hub/
rm -rf models--*
```

## 4. Finalize & Resize
Once space is freed within the container:
1. **Trim the pool:** `zpool_ram trim default`
2. **Export the pool:** `zpool_ram export default` (Use `-f` if busy).
3. **Unmount RAM disk:** `sudo umount -l /mnt/ramdisk`
4. **Restart LXD:** `sudo snap start lxd`

### Decrease LXD Quota
Immediately decrease the container's allowed disk space to prevent a re-lock:
```bash
lxc config device override [MY_CONTAINER] root size=840GiB
```
