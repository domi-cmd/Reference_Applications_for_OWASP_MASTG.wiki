To inspect the backup, one can change the backup transporter from cloud to local, run a backup and extract its files as follows:
# 1. Switch to local instead of cloud backup
Run in terminal (with adb installed):

```bash
adb shell bmgr transport com.android.localtransport/.LocalTransport
```

(Switch back to cloud backup afterwards:)  
Run in terminal:

```bash
adb shell bmgr transport com.google.android.gms/.backup.BackupTransportService
```

# 2. Create the backup
To do so, run in a terminal:

```bash
adb backup com.dkronig.maswe_storage -f myapp_backup.ab 
```

# 3. Unpacking the backup
The backup will be stored in an unreadable .ab file. To unpack this into a .tar file:
(get extractor from here: https://github.com/nelenkov/android-backup-extractor/releases/tag/latest)
Run in terminal:

```bash
java -jar C:\Users\Domi\Tools\abe.jar unpack myapp_backup.ab myapp_backup.tar    
```

Output: 

```bash
40% 80% 98%
6656 bytes written to myapp_backup.tar.
```

# 4. Extracting backup contents
To check the contents of the jar file, you can run in a terminal:

```bash
tar -tvf myapp_backup.tar
```

Output:

```bash
-rw-------  0 1000   1000     1527 Jan 01  1970 apps/com.dkronig.maswe_storage/_manifest
drwx------  0 10225  10225       0 Nov 05 11:20 apps/com.dkronig.maswe_storage/r/.agent-logs
-rw-------  0 10225  10225     225 Nov 05 12:37 apps/com.dkronig.maswe_storage/f/maswe_0001_user_credentials.txt 
-rw-------  0 10225  10225      24 Nov 05 13:00 apps/com.dkronig.maswe_storage/f/profileInstalled  
-rw-rw----  0 10225  10225     161 Nov 05 12:37 apps/com.dkronig.maswe_storage/sp/my_app_prefs.xml  
```

# 5. Unzip backup
Last step is to unzip the backup as to actually view the contents of the file
(get 7zip here: https://www.7-zip.org/)
