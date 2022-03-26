# Mounting BackupHDD

Once set up, 

* a udev-rule identifies the drive where the backups are to be saved
* it creates a symlink "/dev/BACKUPHDD"
* same rule triggers a script, which mounts the BACKUPHDD into /media/BackupHDD

# Prequisites

## entry in `/etc/fstab`

```
/dev/BACKUPHDD /media/BackupHDD ext4 noauto,users 0 0
```

## Script

/usr/bin/mount_backup_hdd.sh

```
#!/bin/bash
mount /dev/BACKUPHDD
```

## udev rule

```
ATTRS{serial}=="...", SYMLINK+="BACKUPHDD", RUN+="/bin/bash /usr/bin/mount_backup_hdd.sh"
```

This rule has to be written during BaSe setup or exchange of the Hard drive. Some user-friendly way has to be provided
