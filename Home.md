# Welcome to the Reference_Application_for_OWASP_MAST wiki!

Here I will describe and detail common techniques and practices used to exploit the implemented vulnerabilities.

## Overview of discussed techniques:
- Run and decompile backup
- Decompile apk file

---

### Run and decompile backup
To inspect the backup, one can change the backup transporter from cloud to local, run a backup and extract its files as follows:
#### 1. Switch to local backup instead of cloud backup
Run in terminal (with adb installed):

```bash
adb shell bmgr transport com.android.localtransport/.LocalTransport
```

(Switch back to cloud backup afterwards:)  
Run in terminal:

```bash
adb shell bmgr transport com.google.android.gms/.backup.BackupTransportService
```

#### 2. To create backup:
Run in terminal:

```bash
adb backup com.dkronig.maswe_storage -f myapp_backup.ab 
```

#### 3. unpack into a .tar file:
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

#### 4. check the contents of the jar file:
Run in terminal:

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

#### 5. unzip backup to actually view the contents of the file
(get 7zip here: https://www.7-zip.org/)

---

### Decompile apk file
#### 1. Since the secret key is hardcoded, anyone with the apk can decompile it as to view the key unencrypted in the source code. One way to do so is to first download jadx-gui to decompile the apk and view the sourcecode visually. Download a stable version of jadx-gui from here
```
https://github.com/skylot/jadx/releases/tag/v1.5.3
```

#### 2. Get the .apk filepath of the installed app by using
```shell
C:\Users\Domi>adb shell pm path com.dkronig.maswe_storage
package:/data/app/~~JwJM_JZXJ90cqDgrGV4mwA==/com.dkronig.maswe_storage-vn02Az_nSTFj-sH8nXvJaA==/base.apk
```

#### 3. Pull the apk using the returned path:
```shell
C:\Users\Domi>adb pull /data/app/~~JwJM_JZXJ90cqDgrGV4mwA==/com.dkronig.maswe_storage-vn02Az_nSTFj-sH8nXvJaA==/base.apk my_app.apk
/data/app/~~JwJM_JZXJ90cqDgrGV4mwA==/com.dkronig.maswe_sto...e pulled, 0 skipped. 117.1 MB/s (23268200 bytes in 0.190s)
```

#### 4. You can then decompile the apk by running:
```shell
C:\Program Files\jadx_gui>jadx-gui-1.5.3.exe "C:\Users\Domi\my_app.apk"
```
This should then open the gui, allowing for easy browsing of the decompiled source code.
