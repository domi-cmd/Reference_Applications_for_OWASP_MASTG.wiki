
# 1. Download apk decompiler
Since the secret key is hardcoded, anyone with the apk can decompile it as to view the key unencrypted in the source code. One way to do so is to first download jadx-gui to decompile the apk and view the sourcecode visually. Download a stable version of jadx-gui from here
```
https://github.com/skylot/jadx/releases/tag/v1.5.3
```

# 2. Get apk filepath
Get the .apk filepath of the installed app by using
```shell
C:\Users\Domi>adb shell pm path com.dkronig.maswe_storage
package:/data/app/~~JwJM_JZXJ90cqDgrGV4mwA==/com.dkronig.maswe_storage-vn02Az_nSTFj-sH8nXvJaA==/base.apk
```

Pull the apk using the returned path:
```shell
C:\Users\Domi>adb pull /data/app/~~JwJM_JZXJ90cqDgrGV4mwA==/com.dkronig.maswe_storage-vn02Az_nSTFj-sH8nXvJaA==/base.apk my_app.apk
/data/app/~~JwJM_JZXJ90cqDgrGV4mwA==/com.dkronig.maswe_sto...e pulled, 0 skipped. 117.1 MB/s (23268200 bytes in 0.190s)
```

# 3. Decompiling the apk
You can then decompile the apk by running:
```shell
C:\Program Files\jadx_gui>jadx-gui-1.5.3.exe "C:\Users\Domi\my_app.apk"
```
This should then open the gui, allowing for easy browsing of the decompiled source code.