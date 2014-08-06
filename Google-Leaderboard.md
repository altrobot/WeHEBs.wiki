### Video Tutorial (Click the image below)
[![](http://img.youtube.com/vi/R_lD5b8iyAU/0.jpg)](http://www.youtube.com/watch?v=R_lD5b8iyAU)

* What is the Google Leaderboard?
Google Game Play provides you with the fancy leaderboard as shown below:
<p align="center">
  <img src="http://wehebs.net/images/leaderboard_1.png" width="300px" />
  <img src="http://wehebs.net/images/BrainSense_screen6.png" width="300px" />
</p>
**Recently, the way to use the Google Leaderboard has been changed. Thus several tutorials that can be found in the Internet are not helpful.**
Therefore, I personally post this about how to use the "New" Google Leaderboard based on successful experience on my [Brain Sense](https://play.google.com/store/apps/details?id=net.wehebs.brainsense).

# First Step: Preparation
### Registering Google Developer Console
You need to create a google checkout account. Do the followings: 
* Log in [Google Developer Console](https://play.google.com/apps/publish/)
* Follow the process. It would be no problem. To register as a developer, we need to pay $25 per year.
* Prepare stuff to fill in the ...
* Upload your app. You might want to see how to release your app. Check [here](https://github.com/altrobot/WeHEBs/wiki/Releasing-App).

### Setting up Google Game Service 
You need to create a Google Game for your app, which can be created in the Game Service Tab in the left tap of Google Developer Console. Refer to the official [tutorial](https://developers.google.com/games/services/console/enabling?)
What you should do to use the Leaderboard is to create more than five "Achievements" even though you will not service the achievements (This might be my misunderstanding.)
Here is a good reference for this process: [tuts+](http://code.tutsplus.com/tutorials/google-play-game-services-achievements--cms-20591)
 * Create a Leaderboard following this good [tutorial](http://code.tutsplus.com/tutorials/google-play-game-services-leaderboards--cms-20700)

### Setting up Libraries for the Leaderboard in Eclipse
Th difficulty that I had is to set up the libraries to use the leaderboard that I created.
You need the following two libraries to set up:
* BaseGameUtils: Not mendatory, but it provides you with APIs to use google game service.
* google-play-service-lib

The [official link](https://github.com/playgameservices/android-basic-samples) to load the BaseGameUtils is not working on Eclipse this time around. There is no "eclipse_compat/libraries/BaseGameUtils" in the repository.
While surfing the Internet, I found these links for the question and answer:
* [Question](http://stackoverflow.com/questions/23849001/basegameutils-googleapiclient-apioptions-cannot-be-resolved-to-a-type)
* [Answer](https://gist.github.com/EmmanuelVinas/ef09a35bcc805ba6deb3)

You need to import two libraries for your target application:
* goole-play-service-lib. Copy the "<your path>adt\sdk\extras\google\google_play_services" to where you want (but not the same workspace where your target application exists.). Import the copied library and set this as a library by checking "Is Library" checkbox in Properties->Android->Library.
* BaseGameUtils. Import the library and set this as a library. Also, this library should add the reference of "google-play-service-lib".

**After importing the BaseGameUtils, You need to replace the BaseGameUtils/GameHelper.java with the one in the Answer.**
There will be three projects in the Eclipse Project Explorer: your target app, BaseGameUtils, google-play-services-lib.
The BaseGameUtils might be included as "main" but it is okay.
* Build target for BaseGameUtils and google-play-service-lib. The build target for these libraries can be set Properties -> Android -> Project Build Target. **The target is not necessary to be the minimum SDK version.** When I set the target to the minimun SDK version (for me, 2.3) then something that I forgot did not work.

# Second Step: Coding
You need to implement codes to use the Leaderboard.
### Setting up XML files
* Creat a res/values/ids.xml and add the following two strings for your settings:
```
<string name="app_id">YOUR_APP_ID</string>
<string name="number_guesses_leaderboard">YOUR_LEADERBOARD_ID</string>
```
* Add the following in the AndroidManifest.xml: 
```
<application>
   ...
   </activity>
   <meta-data
     android:name="com.google.android.gms.games.APP_ID"
     android:value="@string/app_id" />
   <meta-data
     android:name="com.google.android.gms.version"
     android:value="@integer/google_play_services_version" />
</application>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
<uses-permission android:name="android.permission.INTERNET"/>
```
* Add a "Sign-in" Button in your layout file (for me res/layout/activity_main.xml)
```
<com.google.android.gms.common.SignInButton
 android:id="@+id/sign_in_button"
 android:layout_width="wrap_content"
 android:layout_height="wrap_content" />
```

### Setting up Java files
* Change the class to derive in your main activity class:
```
public class MainActivity extends BaseGameActivity 
```
* Prepare to respond to clicks on the sign in/ button in `onCreate`
```
SignInButton signin_= (SignInButton)findViewById(R.id.sign_in_button);
findViewById(R.id.sign_in_button).setOnClickListener(this);
```

* Add the onClickListener
```
signin_.setOnClickListener( new OnClickListener()
{
  @Override
  public void onClick( View _view )
  {
    // google account sign in
    beginUserInitiatedSignIn();
  }
} );
```
By default, the app will automatically attempt to sign-in three times. **You need to add the following code in `onCreaet` not to automatically sign in when starting your app**:
```
// reset the auto sign-in
getGameHelper().setMaxAutoSignInAttempts(0);
```
* Submit the score to the leaderboard
```
Games.Leaderboards.submitScore( getApiClient(), getString(R.string.leaderboard), accuracy_ );
```
* Access the leaderboard with the request code
```
final int BOARD_REQUEST_CODE= 1;
startActivityForResult(Games.Leaderboards.getLeaderboardIntent(
       		        getApiClient(), getString(R.string.leaderboard)), BOARD_REQUEST_CODE );
```

### Useful APIs of Google Services
* Sign-in Check: you can check whether the user account is signed in with `getApiClient().isConnected()`
* Load the user's leaderboard score:
```
private void loadScoreOfLeaderBoard()
{
  Games.Leaderboards.loadCurrentPlayerLeaderboardScore( getApiClient(), getString(R.string.leaderboard), 
    LeaderboardVariant.TIME_SPAN_ALL_TIME, LeaderboardVariant.COLLECTION_PUBLIC)
    .setResultCallback( new ResultCallback<Leaderboards.LoadPlayerScoreResult>()
    {
      @Override
      public void onResult(final Leaderboards.LoadPlayerScoreResult scoreResult)
      {
        if( isScoreResultValid( scoreResult ) )
        {
          user_best_= scoreResult.getScore().getRawScore();
        }
        else
        {
          user_best_= Long.MAX_VALUE;
        }
      }
    });
}

private boolean isScoreResultValid(final Leaderboards.LoadPlayerScoreResult scoreResult)
{
  return scoreResult != null && GamesStatusCodes.STATUS_OK == scoreResult.getStatus().getStatusCode() && scoreResult.getScore() != null;
}
```
You have to replace the **R.string.leaderboard** with yours and **user_best_**, too.

# Troubleshootings
* The message "The application is incorrectly configured. ...": In my case, this message showed up because of wrong client ID. I tried several time to create new client IDs but the created ID disappeared instantly after refreshing.
The reason for my case is that I used the wrong **SHA1 key** when making a releasing version of my app. **You have to use the same SHA1 key when you first created the releasing version of your app. Refer to [this article](http://android-developers.blogspot.kr/2011/06/things-that-cannot-change.html).
In order to check the SHA1 key of your app, please refer to [Releasing App](https://github.com/altrobot/WeHEBs/wiki/Releasing-App)
* **Jar Mismatch Found 2 versions of android-support-v4.jar in the dependency list** Refer to [this Q&A](http://stackoverflow.com/questions/12045568/jar-mismatch-found-2-versions-of-android-support-v4-jar-in-the-dependency-list)

### **Good Luck To You**
If you liked my tutorial? then try my [Brain Sense](https://play.google.com/store/apps/details?id=net.wehebs.brainsense).

# Good References
Here are the best references that I found:
* [tutsplus](http://code.tutsplus.com/tutorials/google-play-game-services-leaderboards--cms-20700)
* [SHA1](http://android-developers.blogspot.kr/2011/06/things-that-cannot-change.html)