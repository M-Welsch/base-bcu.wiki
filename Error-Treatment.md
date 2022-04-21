# Logging

- `Error` will be reported to the user after backup. Situations causing an `Error`-log will eventually cause `Critical` Logs in the future
- `Critical` immediately causes an email to the user and a backup server shutdown

# Errors

## Misc

| Error | raised by | meaning | treatment |
|-|-|-|-|
| ComponentOffError | SbuCommunicator | [[SBU]] does not answer on any uart interface and is therefore not available | inform user, but conduct backup, then shutdown |

## During Backup Conduction

| Error | raised by | meaning | treatment |
|-|-|-|-|
| NetworkError | NetworkShare | Network is unreachable or NAS IP is errant | reschedule backup once by 5 minutes? |
| DockingError | Mechanics | Timeout reached during docking (during undocking no error is raised) | retry a few times, see Notes |
| BackupHddNotAvailable | Drive | Backup HDD doesn't show up after docking | Log error. Retry the whole hardware engaging process (Docking, Powering, Mounting) once. If it happens again, abort, inform the user and shut down |
| MountError | Drive | backup hdd cannot be mounted | abort backup, send Email, engage shutdown timer |
| InvalidBackupSource | BackupSource | only in case of backup via smb, if the backup source directory is not within the shared directory on the NAS | abort backup, send Email, engage shutdown timer |
| BackupSizeRetrievalError | BackupPreparator | cannot obtain free space on backup hdd or cannot obtain space needed for next backup | go on as if there was enough space and wait for Swiper (to be implemented yet) to handle the problem |
| UnmountError | Drive | backup hdd cannot be unmounted | undock anyway, see notes |

## Additional Notes

- on `DockingError`: this can occur, if mechanics got dirty. Retrying might help. However, if this occurs, it has to be reported as a Warning
- on `BackupPartitionError`: maybe backup HDD has been exchanged or not set up yet. In either case, the user has to fix the problem
- on `UnmountError`: most likely someone is still on the backup HDD. He has bad luck then. If someone wants to browse through backups, the access has to be cleared through the webapp first.