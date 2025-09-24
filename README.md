## 📦 WizardCloud Full Disk Backup (DD + PV + GZIP)

# Stream and compress the entire Pi SD card to a mounted Windows share with live progress.

```bash
# Mount Windows Share
sudo mkdir -p /mnt/winshare
sudo mount -t cifs //192.168.40.50/Public /mnt/winshare -o guest,vers=3.0

# 📤 Backup with Progress #📤 Stream and Compress SD Card
sudo dd if=/dev/mmcblk0 bs=4M | pv | gzip > /mnt/winshare/WizardCloud_full.img.gz

#📁 Verify Output
ls -lh /mnt/winshare/WizardCloud_full.img.gz

# Inspect Image Header
gunzip -c /mnt/winshare/WizardCloud_full.img.gz | file -

# 🧪 Restore (Optional)
gunzip -c /mnt/winshare/WizardCloud_full.img.gz | sudo dd of=/dev/mmcblk0 bs=4M

# Archive with Timestamp
mv /mnt/winshare/WizardCloud_full.img.gz /mnt/winshare/WizardCloud_2025-09-25.img.gz
```

> Captures full bootable image with all partitions, metadata, and empty space—compressed and cloud-ready.

#-----------============= Optional -=====------------------------
# if above did not work
Linux Cmds:

Write DD image:
 ==> lsblk		--> check the disk blocks 
			If you're backing up your entire disk, use /dev/sda
			If you're backing up a Pi SD card, it might be /dev/mmcblk0
	
==>	sudo dd if=/dev/mmcblk0 of=~/WizardCloud_full.img bs=4M status=progress conv=sync,noerror      --> store internally

==> sudo dd if=/dev/mmcblk0 bs=4M | gzip | ssh user@192.168.x.x "cat > ~/WizardCloud_full.img.gz"     --> on other PC

sudo apt install cifs-utils  ==> for Cloud Access
1. sudo mkdir -p /mnt/cloudshare           if not worked  =>  sudo umount /mnt/winshare
2. sudo mount -t cifs //192.168.40.50/Public /mnt/winshare -o guest,vers=3.0
3. sudo dd if=/dev/mmcblk0 bs=4M | gzip > /mnt/winshare/WizardCloud_full.img.gz      ==> stream the file
4. ls -lh /mnt/winshare/WizardCloud_full.img.gz				==> check update or for progress install    
				sudo apt install pv and do it again 2, 3 for live update    adding { bs=4M | pv | gzip >  }

