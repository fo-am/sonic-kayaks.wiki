This is all [mostly detailed here](http://www.aoakley.com/articles/2015-10-09-resizing-sd-images.php) - but in case it goes offline, this is what you do when you have an el-cheapo sdcard which doesn't fit the image you have. For the sonic kayaks, most of the disk is empty, so we can squash the partition on the image as a file, chop a bit off and then write it as usual.

Our original sdcard image size is printed out when copying:

    sudo dd if=/dev/mmcblk0 of=kayak-newgps.img bs=5M
    3038+1 records in
    3038+1 records out
    15931539456 bytes (16 GB, 15 GiB) copied, 194.935 s, 81.7 MB/s

Whereas the cheap sdcard in question only has 15624830976 bytes. (df total size in K * 1024)

**Remedy**

Check the image disk structure:

    sudo fdisk -l kayak-newgps.img

    Disk kayak-newgps.img: 14.9 GiB, 15931539456 bytes, 31116288 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x3e7fd08e

    Device            Boot  Start      End  Sectors  Size Id Type
    kayak-newgps.img1        8192   131071   122880   60M  c W95 FAT32 (LBA)
    kayak-newgps.img2      131072 30318591 30187520 14.4G 83 Linux

Using its start sector, we need to mount the second partition (which has the empty space) as a "loopback device" (a disk image within a disk image):

    sudo losetup /dev/loop20 kayak-newgps.img -o $((131072*512))

Then we can use gparted (a gui tool) to resize the partition. Save the output to get the all important new size which we need later:

    sudo gparted /dev/loop20

Once resized to be a bit smaller (in this case 14469120K) than the target sdcard, we need to "turn if off and turn it back on again" to get things to reset with the new size.

    sudo losetup -d /dev/loop20
    sudo losetup /dev/loop20 kayak-newgps.img
    sudo fdisk -l /dev/loop20 
    Disk /dev/loop20: 14.9 GiB, 15931539456 bytes, 31116288 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x3e7fd08e

    Device        Boot  Start      End  Sectors  Size Id Type
    /dev/loop20p1        8192   131071   122880   60M  c W95 FAT32 (LBA)
    /dev/loop20p2      131072 30318591 30187520 14.4G 83 Linux

Hmm, nothing has changed - we need to use fdisk now:

    sudo fdisk /dev/loop0

From the link above:

    fdisk is rather basic to use.

    Enter d 2 to delete the table entry for the second partition
    Enter n p 2 to create a new second partition entry
    Enter the START sector number that you used earlier, as the start sector. In my example it was 122880.
    Enter +NEWSIZE as the new size. Don't forget the plus at the start. This is the new size that you noted down
    before exiting gparted. If your number was in K (kilobytes) or M (megabytes) then type that letter in too (for 
    example +1410048K ).
    Enter w to write the new partition table and exit 

Out end after resize: 29069311

Now we can chop this off the image file, as it won't be needed:

    truncate -s $(((29069311+1)*512)) kayak-newgps.img 

And this should be able to be dd'ed to the new sdcard.
