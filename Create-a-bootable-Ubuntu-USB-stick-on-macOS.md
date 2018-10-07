1. Format the USB stick using the following command:

   ```bash
   sudo diskutil eraseDisk MS-DOS UBUNTU GPT  /dev/disk3
   ```

   Please be aware that `MS-DOS` here is the name of the filesystem -- FAT, and `GPT` here means GUID partition.

1. Write the boot image to the USB stick using the `unetbootin` app.