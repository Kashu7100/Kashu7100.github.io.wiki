First, you need to identify the new hard disk.

press `CTRL+ALT+T` to open a console then type:
```
lsblk
```

You will see something similar with this:
```
loop0    7:0    0 86.6M  1 loop /snap/core/4486
sda      8:0    0    5G  0 disk 
├─sda1   8:1    0  512M  0 part /boot/efi
└─sda2   8:2    0  4.5G  0 part /
sdb      8:16   0   10G  0 disk
sr0     11:0    1 1024M  0 rom 
```

For example, the `sdb` is the new hard disk you want to add.

If the `sdb` it's a new hard disk, you need to format it to ext3 or ext4

```
sudo mkfs.ext4 -j -L NewHDD /dev/sdb
```

Remember that the above command will delete everything on the target hard disk. You can skip this step if there are any data on the hard disk and you want not to lose them.

Now you need the UUID of the new hard disk.

```
sudo blkid /dev/sdb
```

You will see something similar with this:

```
/dev/sdb: LABEL="NewHDD" UUID="5d6c8f68-dcc8-4a91-a510-9bca2aa71521" TYPE="ext4"
```

The next step it's to add the new hard disk in `fstab` for auto mount after reset:

```
sudo nano /etc/fstab
```

And add a new line on the bottom, with the following content:
```
/dev/disk/by-uuid/5d6c8f68-dcc8-4a91-a510-9bca2aa71521 /mnt/NewHDD auto nosuid,nodev,nofail,x-gvfs-show,x-gvfs-name=NewHDD 0 0
```

Remember to replace the `5d6c8f68-dcc8-4a91-a510-9bca2aa71521` and `/mnt/NewHDD` with your own UUID and path where will be mounted, `CTRL+X` then press `Y` and `ENTER` to save it.

To mount it use: `sudo mount -a`, if the result will be:
```
mount: /mnt/NewHDD: mount point does not exist.
```

You must create a mount point `sudo mkdir /mnt/NewHDD` then use again: `sudo mount -a`

Also, you need to change the owner and group of the new hard disk using the next command:
```
sudo chown user:user -R /mnt/NewHDD
```
Replace the: `user:user` with your own user and group that you need it.

### Reference
[1] https://askubuntu.com/questions/125257/how-do-i-add-an-additional-hard-drive