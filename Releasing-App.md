###
# SHA1 fingerprint
* Check SHA1 for debugging
Eclipse -> Windows -> Preferences -> Android -> Build
You can find your SHA1 fingerprint for debugging, which should be different from the releasing one.
* You can use "keytool" executable to extract the SHA1 key from a certificate file.
In Windows, "keytool" is located in `C:\Program Files\Java\jdk1.7.0_51\bin\keytool.exe`
You might want to add the path to your Environment PATH.
e.g. I put space for an alias for the key. It caused a trouble in Windows. You can use "\" and space for the space in your file file. Do not put space in the file name. 
```
keytool -exportcert -alias <alias> -keystore <certificate file>
keytool -exportcert -alias Brain\ Sense -keystore BrainSense
```