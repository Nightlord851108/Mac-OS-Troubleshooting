# Mac OS Troubleshooting

This is a note for troubleshooting the issues I faced on Mac OS.

## Time Machine

### "Mount Failed" error when restore from Time Machine on NAS.

**Problem**: When restoring you Mac OS data with the "Migration Assistant" app, it discovers the Time Machine backup in the NAS, but, however, shows a "Mount Failed" error while selecting a disk.

**Solution**: Mount the Time Machine backup manually and add it to Migration Assistant.

Steps:

1. Skip restore from backup and login to Mac OS.
2. Mount the Time Machine directory with SMB or AFP on your Mac.
3. Open the mounted directory to see if backups exist.
4. Open Terminal.
5. Enter following command to find your time machine backup name:
```
ls /Volumes
```
6. Enter following command to inherit your backup.
```
sudo tmutil inheritbackup "/Volumes/${YOUR_BACKUP_NAME}"
```
7. Reopen the "Migration Assistant" app, and you will see the manual mounted Time Machine appears.
8. Restore with the manual mounted Time Machine.
