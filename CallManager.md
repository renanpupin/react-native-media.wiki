# Android

The Android platform uses the `OneSignal`, a high volume and reliable push notification service for websites and mobile applications. 

For more details see the [Oficial Documentation](https://documentation.onesignal.com/docs).

### Installation

1. Setup the OneSignal: https://documentation.onesignal.com/docs/react-native-sdk-setup.
2. Copy and paste the [`CallManagerNotificationExtenderService.java`](https://raw.githubusercontent.com/renanpupin/react-native-media/feature/callkit/CallManager/android/CallManagerNotificationExtenderService.java) in **PROJECT_NAME/node_modules/react-native-onesignal/android/src/main/java/com.geektime.rnonesignalandroid/**.

4. Add in your project `MainActivity.java` the following import:

```java
// import for configure the display window flags. This make possible to show the application when device is locked.
import android.view.WindowManager;
```

4. Add in your project `MainActivity.java` the following code in the final of the `onCreate` method:

```java
/**
 * MainActivity permission to show when the device is locked.
 */
getWindow().addFlags(
        WindowManager.LayoutParams.FLAG_SHOW_WHEN_LOCKED |
        WindowManager.LayoutParams.FLAG_DISMISS_KEYGUARD |
        WindowManager.LayoutParams.FLAG_TURN_SCREEN_ON |
        WindowManager.LayoutParams.FLAG_ALLOW_LOCK_WHILE_SCREEN_ON);
```

5. Add in your project `MainActivity.java` the following code:

```java
@Override
protected ReactActivityDelegate createReactActivityDelegate() {
    return new CallActivityDelegate(this, getMainComponentName());
}

/**
 * MainActivity call delegator
 */
public static class CallActivityDelegate extends ReactActivityDelegate
{
    // Data call bundle
    private Bundle bundle = null;

    // Main activity reference
    private final @Nullable Activity activity;

    // Main activity call delegator construcor
    public CallActivityDelegate(Activity activity, String mainComponentName)
    {
        super(activity, mainComponentName);
        this.activity = activity;
    }


    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        // bundle is where we put our alarmID with launchIntent.putExtra
        Bundle bundle = activity.getIntent().getExtras();
        if (bundle != null &&
                bundle.containsKey(Call.SESSION_ID) &&
                bundle.containsKey(Call.ROOM_ID) &&
                bundle.containsKey(Call.USER_ID) &&
                bundle.containsKey(Call.NAME) &&
                bundle.containsKey(Call.PROFILE_IMAGE) &&
                bundle.containsKey(Call.IS_LEADER) &&
                bundle.containsKey(Call.VIDEO_HOURS)) {

            this.bundle = new Bundle();
            // put any initialProps here
            this.bundle.putString(Call.SESSION_ID, bundle.getString(Call.SESSION_ID));
            this.bundle.putString(Call.ROOM_ID, bundle.getString(Call.ROOM_ID));
            this.bundle.putString(Call.USER_ID, bundle.getString(Call.USER_ID));
            this.bundle.putString(Call.NAME, bundle.getString(Call.NAME));
            this.bundle.putString(Call.PROFILE_IMAGE, bundle.getString(Call.PROFILE_IMAGE));
            this.bundle.putString(Call.IS_LEADER, bundle.getString(Call.IS_LEADER));
            this.bundle.putString(Call.VIDEO_HOURS, bundle.getString(Call.VIDEO_HOURS));
        }
        super.onCreate(savedInstanceState);
    }

    @Override
    protected Bundle getLaunchOptions() {
        return bundle;
    }

    public static final class Call
    {
        public static final String SESSION_ID = "sessionId";
        public static final String ROOM_ID = "roomId";
        public static final String USER_ID = "id_user";
        public static final String NAME = "name";
        public static final String PROFILE_IMAGE = "profile_img";
        public static final String IS_LEADER = "isLeader";
        public static final String VIDEO_HOURS = "videoHours";
    }
}
``` 

7. Add the following `<service>` in your the main application android `manifest.xml` (not in the `OneSignal manifest.xml`).

```xml
<service
	android:name="com.geektime.rnonesignalandroid.CallManagerNotificationExtenderService"
    android:permission="android.permission.BIND_JOB_SERVICE"
    android:exported="false">
    <intent-filter>
        <action android:name="com.onesignal.NotificationExtender"/>
    </intent-filter>
</service>
```

### Usage

1. The server must send the following push notification `json` structure:

```json
{
	"device_id":"the target device identifier, something like this (g43f7ff9-fbefc-4cfb-8b3f-12lsm5u20fa2)",
	"content": "must exist some content",
	"data":
	{ 
	    "sessionId": "the identifier of the call session", 
	    "roomId": "the identifier of the call room",       
	    "id_user": "the identifier of the caller",    
	    "name": "the name of the receiver",
	    "profile_img": "the caller image link",
	    "isLeader": "true of false, is leader of the chat room?",
	    "videoHours": "video hours available"
	}
}
```
**Impotant**: if some of the `data` fields is missing, the push notification behavior is default (display notification normally).

If `json`   is valid, the main application will open. 

![](https://raw.githubusercontent.com/renanpupin/react-native-media/feature/callkit/CallManager/android/initialProps.png)

And them, in the react-native `JS` layer, handling the `props` constructor attribute you can implement how would like to manage the call.

<br></br>

# IOS

The IOS platform uses the `PushKit` framework to simulate a call. The behavior is very similar with the _WhatsApp_ mobile application. 

### The Apple Certificates and PEM file

- To use the `PushKit`, need the _VoIP Service_ certificate, obviously, you need the Apple permission to your application receive notifications.

- If you want to test, need to create the _PEM_ file. 

> See this tutorial if you want to know how to do: https://stackoverflow.com/a/21253261/2776514

### The Notification as a Call

- When the Application is opened for the first time, the `PushKit` register a _token_. This _token_ must be send to the server to identify which device is.
- The application show a notification, when possible, that has a lost call.
- The server must emit a _push notification_ to start a call.
	- Send another _push notification_ to cancel a call.
- In the application, the own `CallManager` provide a interface to:
	-  **accept** a call: when accepted, it invoke the Application. 
	- **decline** a call: when declined, do nothing.

![CallManager Workflow](https://raw.githubusercontent.com/renanpupin/react-native-media/feature/callkit/CallManager/ios/CallManager%20work%20flow.png)

### Installation

**1.** In the same level of the `AppDelegate`, copy and paste the [`CallManager`](https://github.com/renanpupin/react-native-media/tree/feature/callkit/CallManager) folder.

**2.** Add in your bridge: 
```swift
#import "AppDelegate.h"
```

**3.** In the `AppDelegate.m`: 

**3.1.** Add in the top file the imports and an declaration:

```swift
#import <PushKit/PushKit.h>
#import "<YOUR PROJECT NAME>-Swift.h"

@interface  AppDelegate ()
	@property (nonatomic, strong) CallManager *callManager;
@end
```

<br></br>

>Note that "<YOUR PROJECT NAME>-Swift.h" file do not exist in your project, but you need to import him. This file is intern in your XCode project. 

<br></br>

**3.2.** Add in the final of the `didFinishLaunchingWithOptions`:

```swift 
// instantiate PKPushRegistry object 
PKPushRegistry *pushRegistry;
pushRegistry = [[PKPushRegistry  alloc] initWithQueue:dispatch_get_main_queue()];
pushRegistry.delegate = self;
pushRegistry.desiredPushTypes = [NSSet  setWithObject:PKPushTypeVoIP];

// instantiate CallManager object
_callManager = [[CallManager alloc]init];
[_callManager requestAuthorization:application appDelegate:self];
```

**3.3.** Add the following methods:

```swift 
- (void)pushRegistry:(PKPushRegistry *)registry didUpdatePushCredentials:(PKPushCredentials *)credentials forType:(NSString *)type {
}

- (void)pushRegistry:(PKPushRegistry *)registry didReceiveIncomingPushWithPayload:(PKPushPayload *)payload forType:(NSString *)type {
	[_callManager  didReceiveIncomingPushWith:payload.dictionaryPayload];
}
```

### Usage

Use in the `componentDidMount`:
- The `CallManager.requestAuthorization()` request the application authorization to receive notification. If `CallManager.requestAuthorization()` return `true`, then the other functions will work properly. 
- Do not forget to get and register the device token in your server. The `CallManager.requestDeviceToken` return the token in string. The token must have 64 characters.

In the `componentDidMount:`
```javascript
/**
 * Request the PushKit in the native modules the authorization to receive push notification. And if authorization is granted, get the device token.
 */
let granted = await CallManager.requestAuthorization();
if ( granted ) {
    console.log("User notification request authorization: " + granted);
    console.log("Get the device token: " + await CallManager.requestDeviceToken());
}
```

In some application event  callback going active;
```swift
/**
 * In the event of application going active. We used DeviceManager.setProximityChangedCallback
 */
DeviceManager.setProximityChangedCallback(async (state) => {
    switch (state) {
        case ProximityState.ONACTIVE:
            console.log("current state active");
            let granted = await CallManager.requestAuthorization();
	        if ( granted ) {
	            switch ( await CallManager.requestCallStatus() ) {
	                case CallManager.Response.INCOMING_CALL:
	                    console.log("Incoming data: " + await CallManager.getCallData());
	                    break;
	                case CallManager.Response.LOST_CALL:
	                    console.log("Losted data: " + await CallManager.getCallData());
	                    break
	                default: return;

	            }
	        }
            break;
        default:
    }
});
```

# Variables
This section represents the `enum` .

___

>**Response**: use to identify the `CallManager.requestCallStatus()`.
>
>|                 | Description     | Value 
>| :-------------  |:-------------:  |:-----:
>| NONE | Nothing to report | -1    
>| INCOMING_CALL     | Exist an incoming call. Use `CallManager.getCallData()`  to know who are calling    | 0    
>| LOST_CALL     | Exist an lost call. Use `CallManager.getCallData()`  to know who called | 1    


   
Example:

```javascript
let granted = await CallManager.requestAuthorization();
if ( granted ) {
    switch ( await CallManager.requestCallStatus() ) {
        case CallManager.Response.INCOMING_CALL:
            console.log("Incoming data: " + await CallManager.getCallData());
            break;
        case CallManager.Response.LOST_CALL:
            console.log("Losted data: " + await CallManager.getCallData());
            break
        default: return;
    }
} else {
	console.log("Do not have permission to receive notification.");
}
```

# Functions

## requestAuthorization
> The application need the user authorization to receive push notification. When the user open the application for the first time, the `PushKit Framework` is responsible to request the user.
> Return `true`  if the application has authorization to receive `push notification`. Else return `false`. 
> Remember, this library uses the `PushKit`.

```javascript
await CallManager.requestAuthorization();
```

| Returns|Description|
|:-------------|:-------------
| boolean   | Return `true`  if the application has authorization to receive `push notification`. Else return `false`.

<br>

Example:
```java
var response = await CallManager.requestAuthorization();
if ( response ) {
	console.log("Authorization granted! The application can receive call.");
} else {
	console.log("Authorization not granted! The application can not receive call.");
}
```

## requestDeviceToken

> To receive an push notification, obviously, the sender must to know to "who" (or better, to witch device in the world). The device token is an unique identifier of the device. When the `PushKit Framework` is registered in the application, It expose the device token. To get this token, use this function and register in your server the token.

**Important:** if the certificate in the Apple Developers Painel was not generated properly, the `PushKit Framework` will never be registered in the application.

```javascript
await CallManager.requestDeviceToken();
```

| Returns|Description|
|:-------------|:-------------
| string   | Return the application token. It is a string with 64 characters. Return empty if the certificate was not generated properly, the `PushKit Framework` will never be registered in the application.

<br>

Example:
```java
var response = await CallManager.requestDeviceToken();
if ( response != "" ) {
	console.log("We got!");
	// response must be something like this 040984CD63CB6F625DD0C5145A6A38AAAC5T2BC2BB2F35AA355B599BFA4BF36D
} else {
	console.log("Ops!");
}
```

## requestCallStatus

> When the user accept or want to see the lost call touching in the notification interface, in the native modules layer already have the data store, but the react-native `JavaScript` do not know. This function must be called when the application is going from **foreground** or **background** to **active**. 

```javascript
await CallManager.requestCallStatus();
```

| Returns|Description|
|:-------------|:-------------
| int   | Use the `CallManager.Response` to identify the status of the call (if exist one).

<br>

Example:
```java
switch ( await CallManager.requestCallStatus() ) {
    case CallManager.Response.INCOMING_CALL:
        console.log("Incoming data: " + await CallManager.getCallData());
        break;
    case CallManager.Response.LOST_CALL:
        console.log("Losted data: " + await CallManager.getCallData());
        break;
    case CallManager.Response.LOST_CALL:
	    console.log("Nothing!!!");
        break;
    default: return;
}
```

## getCallData

> When exist a call (`Response.INCOMING_CALL`) or a lost call (`Response.LOST_CALL`), may get the data of the callers using this function.

```javascript
await CallManager.getCallData();
```

| Returns|Description|
|:-------------|:-------------
| string   | Is in a `JSON` formatwith the following structure: { "aps": { "name":"name of the caller", "imageUrl": "link of the image of the caller", "session": "session to connect to", "timeStamp": "Timestamp (epoch). Time when the caller send the request. example: 1523018017", "keepAlive": "Timestamp (epoch). Tollerance of the time to stay alive the call.", "token": "some-token" }}

<br>

Example:
```swift
let data = await CallManager.getCallData();
/**
* data is a string with a JSON structure:
* 
* {
* 	"aps": { 
* 		"name":"name of the caller",
* 		"imageUrl": "link of the image of the caller", 
* 		"session": "session to connect to", 
* 		"timeStamp": "Timestamp (epoch). Time when the caller send the request. example: 1523018017", 
* 		"keepAlive": "Timestamp (epoch). Tollerance of the time to stay alive the call.", 
* 		"token": "some-token"
* 	}
* }
*/
```

## playRingtone

> Start a ringtone audio playback. The audio file must exist in the main bundle.
```javascript
async playRingtone(name : string, audioOutputRoute = AudioManager.OutputRoute.DEFAULT_SPEAKER, loop = false) : boolean
```

| Returns|Description|
|:-------------|:-------------
| boolean   | `true` or `false`. `true` if the audio file exist and the execution started with success. Else `false`.

<br>

| Parameter|Description|
|:-------------|:-------------
| name   | the audio file path.
|audioOutputRoute| (optional) the audio output route. By default is the midia audio output.
|loop| (optional) `boolean` type. By default is `false`. `true` to infinite loops. `false` to play just once.

<br>

Example:
```swift
let response = await CallManager.playRingtone("ringtone", AudioManager.OutputRoute.DEFAULT_SPEAKER, true);
if ( response ) {
	// ringtone is playing
} else {
	// ringtone is not playing
}
```

## stopRingtone

> Stop a ringtone audio playback. May be used to stop an audio playback playing another audio in sequence.  The audio file must exist in the main bundle.
```javascript
async stopRingtone(name : string, audioOutputRoute = AudioManager.OutputRoute.DEFAULT_SPEAKER) : boolean
```

| Returns|Description|
|:-------------|:-------------
| boolean   | `true` or `false`. `true` if the audio file exist and the execution started with success. Else `false`.

<br>

| Parameter|Description|
|:-------------|:-------------
| name   | the audio file path.
|audioOutputRoute| (optional) the audio output route. By default is the midia audio output.

<br>

Example:
```swift
let response = await CallManager.stopRingtone("busytone", AudioManager.OutputRoute.DEFAULT_SPEAKER);
if ( response ) {
	// ringtone is playing
} else {
	// ringtone is not playing
}
```
