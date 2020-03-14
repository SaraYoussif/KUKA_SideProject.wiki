# TODO: add pics and default files
# Shrink/Decrease the filesystem size (reclaim unused space)
1. Get partitions information and see which one is the SD Card
    ```bash
    df -l -h -B 1M -l --output=used,avail,pcent,source,target
    ```
2. Unmount the last (large) partition
    ```bash
    sudo umount /dev/mmcblk0p2
    ```
3. Check the filesystem for errors
    ```bash
    sudo e2fsck -f -v -p -D -tt -C 0 /dev/mmcblk0p2
    ```
4. Expand the filesystem to fill the partition in case it wasn't already expanded, this is needed to ensure that the filesystem and the partition size are aligned in size, otherwise it may cause an error later
    ```bash
    sudo resize2fs -p /dev/mmcblk0p2
    ```
5. Shrink the filesystem to the absolute minimum by repeating this command multiple times
    ```bash
    sudo resize2fs -p -M /dev/mmcblk0p2
    ```

***

# Shrink/Decrease the partition size
1. Get the size of the new filesystem in `MB` and save these 2 fields: `Block count` and `Block size`.

    Multiply them together to get the filesystem size in `Bytes` then divide by (1024*1024 = 1048576) and round up to convert it to `MB`
    ```bash
    sudo dumpe2fs -f -h /dev/mmcblk0p2 | grep Block
    ```
2. Re-check the filesystem for errors
    ```bash
    sudo e2fsck -f -v -p -D -tt -C 0 /dev/mmcblk0p2
    ```
3. Run `fdisk` command on the whole SD Card (not just the large partition).

    Changes will remain in memory only, until you decide to write them
    ```bash
    sudo fdisk /dev/mmcblk0
    ```

4. Press `P` to check for the available partitions informations, save the `Start` sector of the second/large partition
5. Press `D` to delete the large partition and select its ID when prompted
6. Press `N` to create a new partition and select `P` for primary (partition type)
7. Press `2` when prompted for partition number
8. When prompted for the `Start` sector type the previously saved number in step (4)
9. When prompted for the last sector, you have 2 methods:

    1. Type the size in `MB` from step (1) directly like so, ex: `+123M`

    2. Multiply the number from step (1) by `2048` to convert it to sectors, then add the first sector and subtract `1`, the equation is:

        `last sector = (first sector - 1) + (size in MB * 2048)`
10. If prompted to remove the `ext4` signature type `N` for `No`
11. Press `P` again to make sure everything is as required/needed
12. Finally press `W` to write the changes to the SD Card and exit the tool
13. Re-check filesystem again for errors
    ```bash
    sudo e2fsck -f -v -p -D -tt -C 0 /dev/mmcblk0p2
    ```
14. Mount the partition, the expression \`whoami\` is automatically replaced with the username
    ```bash
    sudo mkdir -p /media/`whoami`/rootfs
    sudo mount /dev/mmcblk0p2 /media/`whoami`/rootfs
    ```

***

# Resetting the image to a default configuration
1. Boot up the Raspbian OS and copy `resize2fs_once` to:

    `/etc/init.d/`

    then run the follwoing commands:
    ```bash
    sudo chmod +x /etc/init.d/resize2fs_once
    sudo update-rc.d resize2fs_once defaults
    ```
2. In `/boot/cmdline.txt` add this:

    `quiet init=/usr/lib/raspi-config/init_resize.sh`

3. On Linux OS, mount the SD Card then copy `wpa_supplicant.conf` to:

    `/etc/wpa_supplicant/`
4. Create an empty file in `/boot` called `ssh` to enable login from `SSH`
5. Remove the directory `System Volume Information` from `/boot` created by Windows

***

# Create an image (.img file) from the SD Card
1. run `fdisk` on the SD Card and make sure the units are set to sectors, press `P` to print the partition table and read the **end** sector of the **last** partition
    ```bash
    sudo fdisk -u=sectors -l /dev/mmcblk0
    ```

2. Add `1` then divide by `2048` to convert sectors to MB and round up to the nearest whole number.

    Each sector = 512 bytes, check the output of fdisk from previous step.
    ```bash
    sudo dd if=/dev/mmcblk0 bs=1M count=<size in MB> status=progress of=~/rpiros.img
    ```
    This will create `rpiros.img` in the home directory of the current user.
