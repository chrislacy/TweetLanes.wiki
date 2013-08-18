## Download and install Android Studio

## Clone the source from Github

## Setup the Tweet Lanes project in Android Studio

## Credentials

To build and use the app, you'll need to create your own Twitter application (and App.net application, if you have a developer account).

### Twitter

* [Create a Twitter application](https://dev.twitter.com/apps) on the Twitter Developer site
* For the callback URL, use http://www.tweetlanes.com/tweetlanes-auth-callback
* Once you create it, go to it's settings.
* Inside *Application Type*:

	* Make sure _Allow this application to be used to Sign in with Twitter_ is checked
	* Set the _Access_ to Read, Write and Access direct messages

* Now that you have the Twitter app configured, open the java file: [android/client/src/com/tweetlanes/android/Constant.java](https://github.com/chrislacy/TweetLanes/blob/master/android/client/src/com/tweetlanes/android/Constant.java) and modify your _TWITTER_CONSUMER_KEY_ and _TWITTER_CONSUMER_SECRET_ variables with the ones from your Twitter app.

### App.net

App.net usage requires a similar set of steps. You will need to be a registered App.net developer, which costs $100 per year.

* [Create an App.net application](https://account.app.net/developer/app/create/) on the App.net developer site.
* Set the callback URL to tweetlanes-auth-callback:///
* Now that you have the App.net app configured, open the java file: [android/client/src/com/tweetlanes/android/Constant.java](https://github.com/chrislacy/TweetLanes/blob/master/android/client/src/com/tweetlanes/android/Constant.java) and modify your _APPDOTNET_CONSUMER_KEY_ and _APPDOTNET_CONSUMER_SECRET_ variables with the ones from your app. If you don't have an App.net developer account, just make it anything so the application compiles.