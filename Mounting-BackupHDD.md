# Mounting BackupHDD

Once set up, 

* a udev-rule identifies the drive where the backups are to be saved
* it creates a symlink "/dev/BACKUPHDD"
* BaSe can then run the `mount /dev/BACKUPHDD` command

# Prequisites

## entry in `/etc/fstab`

```
/dev/BACKUPHDD /media/BackupHDD ext4 noauto,users 0 0
```

## udev rule

```
ATTRS{serial}=="...", SYMLINK+="BACKUPHDD", RUN+="/bin/bash /usr/bin/mount_backup_hdd.sh"
```

This rule has to be written during BaSe setup or exchange of the Hard drive. Some user-friendly way has to be provided
