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

* Export your app with certificate key
Right click on your project on Eclipse. Android Tools->Export signed application package.
You have to use the same certificate file for the same application.

# Troubleshootings
* When you cannot create client ID due to the different SHA1. Refer to [this article](http://stackoverflow.com/questions/24977171/unable-to-create-android-client-id-in-app-engine-dev-console)
I had the same problem and created a new client ID with the right SHA1 key that I used at first releasing my app.

# Good Luck To You
If you liked my tutorial? then try my [Brain Sense](https://play.google.com/store/apps/details?id=net.wehebs.brainsense).

# References
* [Google Developer](http://developer.android.com/tools/publishing/app-signing.html)
* [Korean Page](http://pu1027.tistory.com/29)
* [Tutorial](http://www.srccodes.com/p/article/23/build-android-application-package-file-apk-using-eclipse-ide-and-android-development-tools-adt-plugin)