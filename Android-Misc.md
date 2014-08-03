* Custom Listview
 - http://www.learn2crack.com/2013/10/android-custom-listview-images-text-example.html

* Full Screen
```
<application
  android:allowBackup="true"
  android:icon="@drawable/ic_launcher"
  android:label="@string/app_name"
  android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
```

* Sharing via
http://code.tutsplus.com/tutorials/android-sdk-implement-a-share-intent--mobile-8433

* Taking a Snapshot
http://androidresearch.wordpress.com/2013/01/06/taking-a-screenshot-of-current-activity-in-android/

* Centering Image
```
<p align="center">
  <img src="http://wehebs.net/images/BrainSense_screen6.png" width="300px" />
</p>
```

* SMART_BANNER
Error Message: not enough space to show ads .. ...
It is because the layout margins are not enough. Check your layout margins if there are margins.

* Portrait Mode
Set this in your AndroidManifest.xml and refer to this [Q&A](http://stackoverflow.com/questions/4885620/force-portrait-orientation-mode)
```
<activity
   ...
   android:screenOrientation="portrait" >
</activity>
```
# Good Luck To You
If you liked my tutorial? then try my [Brain Sense](https://play.google.com/store/apps/details?id=net.wehebs.brainsense).

