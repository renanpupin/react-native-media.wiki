
# CallManager

This manager is completely different for Android and IOS.
The CallManager **objective**  is the server to wakeup the Application in background when is receiving a call.

- **Background**: Device locked, the application is closed, inactive, dead or in background.

The behaviour, permissions and the possibilities are very different:
- **Android**: The `Service` and `BroadcastReceiver` class with
[`SocketIO`](https://socket.io/)  class is used in your native component.
- **IOS**: The `PushKit` simulate a call like _WhatsApp_.

**Start a call**: a message has to be send by the socket 

<br></br>

# Android:

### manifest.xml

In the main application need to add the following permissions in the `manifest.xml`:

```java
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="android.permission.DISABLE_KEYGUARD" />
```

### MainActivity.java

In the `MainActivity.java` need to do the following changes: :

1. in  `onCreate` add the following line:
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
3. Add the the following class:
```java
/**
 * MainActivity call delegator.
  */
public static class CallActivityDelegate extends ReactActivityDelegate  
{  	
    private Bundle bundle = null;  
    private final @Nullable Activity activity;  
  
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
                bundle.containsKey(CallManagerModule.Call.SESSION_ID) &&  
                bundle.containsKey(CallManagerModule.Call.ROOM_ID) &&  
                bundle.containsKey(CallManagerModule.Call.USER_ID) &&  
                bundle.containsKey(CallManagerModule.Call.NAME) &&  
                bundle.containsKey(CallManagerModule.Call.PROFILE_IMAGE) &&  
                bundle.containsKey(CallManagerModule.Call.IS_LEADER) &&  
                bundle.containsKey(CallManagerModule.Call.VIDEO_HOURS)) {  
            this.bundle = new Bundle();  
            // put any initialProps here  
			this.bundle.putString(CallManagerModule.Call.SESSION_ID, bundle.getString(CallManagerModule.Call.SESSION_ID));  
            this.bundle.putString(CallManagerModule.Call.ROOM_ID, bundle.getString(CallManagerModule.Call.ROOM_ID));  
            this.bundle.putString(CallManagerModule.Call.USER_ID, bundle.getString(CallManagerModule.Call.USER_ID));  
            this.bundle.putString(CallManagerModule.Call.NAME, bundle.getString(CallManagerModule.Call.NAME));  
            this.bundle.putString(CallManagerModule.Call.PROFILE_IMAGE, bundle.getString(CallManagerModule.Call.PROFILE_IMAGE));  
            this.bundle.putString(CallManagerModule.Call.IS_LEADER, bundle.getString(CallManagerModule.Call.IS_LEADER));  
            this.bundle.putString(CallManagerModule.Call.VIDEO_HOURS, bundle.getString(CallManagerModule.Call.VIDEO_HOURS));  
        }  
        super.onCreate(savedInstanceState);  
    }
```
4. And the following method in the `MainActivity.java` class:
```java
@Override
protected ReactActivityDelegate createReactActivityDelegate() {
    return new CallActivityDelegate(this, getMainComponentName());
}
```
5. **Usage**: In the `App.js` Component constructor, can be accessed like this:
```javascript
constructor(props) {
    super(props);
    console.log(props.sessionId);
    console.log(props.roomId);
    console.log(props.id_user);
    console.log(props.name);
    console.log(props.profile_img);
    console.log(props.isLeader);
    console.log(props.videoHours);
}
```

# Variables
This section represents the `enum` .

___

>**Response**: used to identify the response of the `connectSocketIO` function.
>
>|                 | Description     | Value 
>| :-------------  |:-------------:  |:-----:
>| INPUT_ERROR | some data is missing or corrupted in the input | 0    
>| BRIDGE_ACCESS_ERROR     | bridge is destroyed or bad instantiation     | 1    
>| UNKNOWN_ERROR     | no ideia     | 2    
>| SERVICE_STARTED     | Service started with success, NOT known if the connection was a success     | 3    

Example:

```javascript
CallManager.Response.INPUT_ERROR
CallManager.Response.BRIDGE_ACCESS_ERROR
CallManager.Response.UNKNOWN_ERROR
CallManager.Response.SERVICE_STARTED
```


# Functions

## connectSocketIO
> Connect or reconnect even if it is already connected the Application with the server.  

```javascript
await CallManager.connectSocketIO(String ipAddress, String mainBundlePackageName, String serverChannel, Promise promise)
```

| Parameter |Description|
|:-------------|:-------------
| ipAddress   			| the server ip address for the application connect.
|mainBundlePackageName	| the Main Application complete package name
|serverChannel 			| the channel for the application listen if is incoming a call
|promise 				| the promise to return is process response. Important to known that this method not return if the application connected with the server properly because the `Service` is a independent component. 

<br>

| Returns|Description|
|:-------------|:-------------
| int   | use `enum CallManager.Response` to identify the responses.

<br>

Example:
```java
async () => {
	/* (ipAddress) Use "http://10.0.2.2:3000" to test locally in the Android Emulator.
	*/
	var response = await CallManager.connectSocketIO("http://10.0.2.2:3000", "com.mediatest", "chat message");
	switch (response) {
	        case CallManager.Response.INPUT_ERROR:
	            alert("Some input is corrupted or missing");
	            break;
	        case CallManager.Response.BRIDGE_ACCESS_ERROR:
	            alert("Bridge is destroyed or bad instantiation");
	            break;
	        case CallManager.Response.UNKNOWN_ERROR:
	            alert("No ideia, but got a error");
	            break;
	        case CallManager.Response.SERVICE_STARTED:
	            alert("Service started with success, NOT known if the connection was a success");
	            break;
	    default:
	}
}
```

# IOS:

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

![CallManager Workflow](https://raw.githubusercontent.com/HaroldoTeruya/mediatest/master/CallManager_work_flow.png)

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
#import "mediatest-Swift.h"

@interface  AppDelegate ()
	@property (nonatomic, strong) CallManager *callManager;
@end
```

**3.2.** Add in the final of the `didFinishLaunchingWithOptions`:

```swift 
// instantiate PKPushRegistry object 
PKPushRegistry *pushRegistry;
pushRegistry = [[PKPushRegistry  alloc] initWithQueue:dispatch_get_main_queue()];
pushRegistry.delegate = self;
pushRegistry.desiredPushTypes = [NSSet  setWithObject:PKPushTypeVoIP];

// instantiate CallManager object
_callManager = [[CallManager  alloc]init];
[_callManager  requestAuthorization:application bridge:_bridge  appDelegate:self];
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