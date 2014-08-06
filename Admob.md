### Video Tutorial (Click the image below)
[![](http://img.youtube.com/vi/0V7BSiTOj94/0.jpg)](http://www.youtube.com/watch?v=0V7BSiTOj94)

Inserting AD using [Admob](http://admob.com) has been changed. They say Google Mobile App SDK under v6.4.1 will not be used from August 31, 2014.
The basic tutorial to insert AD into your app is shown in [Google Developer](https://developers.google.com/mobile-ads-sdk/docs/admob/fundamentals?hl=en)

This tutorial is written on 1 August, 2014.
There are two methods to implement the above: coding in java file and adding stuff in xml file.
I prefer the second, adding stuff in xml file.

* Add the following in the layout xml file with your YOUR_AD_UNIT_ID:
```
<com.google.android.gms.ads.AdView android:id="@+id/adView"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_gravity="bottom"
ads:adUnitId="<YOUR_AD_UNIT_ID>"
ads:adSize="BANNER" />
```
You need to replace the <YOUR_AD_UNIT_ID> with your ad unit id, which starts "ca-app-pub-xxxxxxxxxxx" where you can find in your admob account site.

* Add the following in your source file:
```
import com.google.android.gms.ads.*;
AdView ad_view_;
ad_view_= (AdView)this.findViewById(R.id.adView);
AdRequest adRequest= new AdRequest.Builder()
//        .addTestDevice("<YOUR_TEST_DEVICE>")
    	   .build();
ad_view_.loadAd(adRequest);
```
You can find your device ID in LogCat after you add the code above.
Simply filter the messages with "Ad" then you will find the following message:
```
Use AdRequest.Builder.addTestDevice("<XXXXXXXXXXXXXXXXXXXXXXXXX>") to get test ads on this device.
```
* Add the codes shown 
```
@Override
public void onResume()
{
  super.onResume();
  if( ad_view_ != null )
  {
    ad_view_.resume();
  }
}
@Override
public void onPause()
{
  if( ad_view_ != null )
  {
    ad_view_.pause();
  }
  super.onPause();
}
@Override
protected void onDestroy()
{
  // Destroy the AdView.
  if( ad_view_ != null )
  {
    ad_view_.destroy();
  }
  super.onDestroy();
}
```
* Add the following `<activity androi:` and set permissions in the AndroidManiefest.xml
```
...
</activity>
<activity android:name="com.google.android.gms.ads.AdActivity"
  android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>
...
</application>
 <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
 <uses-permission android:name="android.permission.INTERNET"/>
```

# Troubleshootings
* **Error string types not allowed at android:configChanges in manifest file**
screenSize & smallestScreenSize attributes are not available in android SDK 10. They are been introduced in API level 13.
Refer to [this Q&A](http://stackoverflow.com/questions/11208729/error-string-types-not-allowed-at-androidconfigchanges-in-manifest-file).

# Good Luck To You
If you liked my tutorial? then try my [Brain Sense](https://play.google.com/store/apps/details?id=net.wehebs.brainsense).
