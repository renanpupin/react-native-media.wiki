https://www.lucidchart.com/documents/edit/786c76e1-e47c-4e48-b64e-52939cbe0354/0

> `int`: the sample rate expressed in Hertz. 44100Hz is currently the only rate that is guaranteed to work on all devices, but other rates such as 22050, 16000, and 11025 may work on some devices.

// TODO audio_recorder_workflow

### Function:

|  						| Android  | IOS
| :------------ | :-----: |-----:
| start      			|   ✓      |  ✓
| stop  				|   ✓      |  ✓
| destroy  				|   ✓      |  ✓

<br></br>
<br></br>


# Variables
This section represents the `enum`'s . 

___

>**Response**: set of named values enumerator type. Each value represents an type of response.
>
>|                 	  | Description | Value | Android | IOS
>| :-------------  |:-------------:  |:-----:|:-----:  |:-----:
>| IS_RECORDING         	   | Already exist a record process |0 |✓|✓
>| SUCCESS                    	   | Can start record process |1|✓|✓
>| FAILED                              | Can not start record process |2|✓|✓
>| UNKNOWN_ERROR       | No ideia, but something is wrong... |3|✓|✓
>| INVALID_AUDIO_PATH | The path where the audio must be temporary stored is invalid |4|✓|✓
>| NOTHING_TO_STOP 	   | Can not stop something that never started |5|✓|✓
>| NO_PERMISSION			   | Do you have permission in the manifest.xml or the user has permission? |6|✓|✓

Example:

```javascript
let response = await RecorderManager.stop();
switch ( response ) {
	case RecordManager.Response.NOTHING_TO_STOP:
		console.log("Can not stop something that never started");
		break;
	case RecordManager.Response.SUCCESS:
		console.log("Can start record process");
		break;
}
```

<br>
<br>

>**Event**: set of named values enumerator type. Each value represents an event.
>
>|  | Description| Value|Android  | IOS
>| :-------------  |:-------------:  |:-----:|:-----:  |:-----:
>| ON_STARTED               |Record callback start event               |"ON_STARTED"|✓|✓
>| ON_TIME_CHANGED |Record time progress callback in ms |"ON_TIME_CHANGED"|✓|✓
>| ON_FINISHED              |Record process callback event finish|"ON_FINISHED"|✓|✓

Example:

```javascript
DeviceEventEmitter.addListener(RecorderManager.Events.ON_TIME_CHANGED, (currentTime) => {
	// currentTime is an int type.
	// currentTime is in mili-seconds.
});
```
<br>
<br>

>**AudioEncoder**: set of named values enumerator type. Each value represents an event. 
>
>|  | Description| Value|Android  | IOS
>| :-------------  |:-------------:  |:-----:|:-----:  |:-----:
>| AAC           |AAC Low Complexity (AAC-LC) audio codec |"aac" |✓|
>| AAC_ELD  |Enhanced Low Delay AAC (AAC-ELD) audio codec |"aac_eld" |✓|
>| AMR_NB   |AMR (Narrowband) audio codec|"amr_nb"  |✓|
>| AMR_WB  |AMR (Wideband) audio codec|"amr_wb" |✓|
>| HE_AAC    |High Efficiency AAC (HE-AAC) audio codec|"he_aac"   |✓|
>| VORBIS     |Ogg Vorbis audio codec|"vorbis"     |✓|
>| DEFAULT  | Default | Anything here |✓|

// TODO need to see this
>**AudioOutputFormat**: set of named values enumerator type. Each value represents an event. 
>
>|  | Description| Value|Android  | IOS
>| :-------------  |:-------------:  |:-----:|:-----:  |:-----:
>| MPEG_4           |AAC Low Complexity (AAC-LC) audio codec |"mpeg_4" |✓|✓
>| AAC_ADTS  |Enhanced Low Delay AAC (AAC-ELD) audio codec |"aac_adts" |✓|
>| AMR_NB   |AMR (Narrowband) audio codec|"amr_nb"  |✓|
>| AMR_WB  |AMR (Wideband) audio codec|"amr_wb" |✓|
>| THREE_GPP    |High Efficiency AAC (HE-AAC) audio codec|"three_gpp"   |✓|
>| WEBM     |Ogg Vorbis audio codec|"webm"     |✓|

<br>
<br>

# Functions

## start

> This function start the record process even if exist an record process.
>  - The Event.ON_STARTED is invoked when start the record process with success.
>  - If already exist an process, the Event.ON_ENDED and Event.ON_STARTED is invoked if everything going well.

```javascript
await RecorderManager.start (
	path,
	audioOutputFormat =    this.AudioOutputFormat.MPEG_4,  
	timeLimit =            this.DEFAULT_TIME_LIMIT,        
	sampleRate =           this.DEFAULT_SAMPLE_RATE,       
	channels =             this.DEFAULT_CHANNEL,           
	audioEncoding =        this.AudioEncoder.AAC, 
	audioEncodingBitRate = this.DEFAULT_ENCODING_BIT_RATE
) : int
```
| Parameter|Description|
|:-------------|:-------------
|path| the absolute audio path.
|audioOutputFormat| audio output format. Use this.AudioOutputFormat to see available formats.
|timeLimit| audio encoder to process. Use this.AudioEncoder to see available audio encoder.
|sampleRate| record process duration in milisecs.
|channels| number of samples of audio carried per second, measured in Hz.
|audioEncoding| recommendation is 1.
|audioEncodingBitRate| bits stored/recorded by second
 
<br>

| Returns|Description|
|:-------------|:-------------
|int| return an this.Response value as response.

<br>

Example:
```java
async () => {
	let response = await RecorderManager.start(await DirectoryManager.getDocumentDirectoryPath() + "/test.acc");
	switch ( response ) {
		case RecorderManager.Response.IS_RECORDING:
			console.log("Manager already is recording audio");
			break;
		case RecorderManager.Response.SUCCESS:
			console.log("Process started with success");
			break;
		case RecorderManager.Response.FAILED:
			console.log("Process can not be executed or failed trying to execute");
			break;
		case RecorderManager.Response.UNKNOWN_ERROR:
			console.log("Unknown error occurred trying to execute");
			break;
		case RecorderManager.Response.INVALID_AUDIO_PATH:
			console.log("The path where the audio must be temporary stored is invalid");
			break;
	    case RecorderManager.Response.NOTHING_TO_STOP:
	        console.log("There is no record process to stop");
	        break;
	    case RecorderManager.Response.NO_PERMISSION:
	        console.log("Did you not forget ass permission manifest.xml or no user permission?");
	        break;
	}
}
```

<br>
<br>


## stop
> This function stop the audio record process.
```javascript
async RecorderManager.stop() : int
```

<br>

| Returns|Description|
|:-------------|:-------------
|int| return an this.Response value as response.

<br>

Example:
```javascript
 async () => {
     let response = await RecorderManager.stop();
     switch ( response ) {
     	case RecordManager.Response.NOTHING_TO_STOP:
     		console.log("Can not stop something that never started");
     		break;
     	case RecordManager.Response.SUCCESS:
     		console.log("Can start record process");
     		break;
     }                                

     let sucess = await AudioManager.loadPlay(await DirectoryManager.getDocumentDirectoryPath() + "/test.acc", 0, false, 0);
     console.log("load and play: " + sucess);
}
```

<br>
<br>

## destroy

> This function stop and release the resources of the the audio record process.
```javascript
async RecorderManager.stop() : void
```