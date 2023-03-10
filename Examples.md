# Examples

## Adding Video Calling to your App

In this module, the main class type is `AgoraClient`. To create a basic instance of this class, you only need your Agora App Id (Refer to [this](https://www.agora.io/en/blog/how-to-get-started-with-agora) article to generate your App Id) and a channel name:

```dart
final AgoraClient client = AgoraClient(
  agoraConnectionData: AgoraConnectionData(appId: "<--App Id-->", channelName: "test"),
  enabledPermission: [Permission.camera, Permission.microphone],
);
```

From here, place the `AgoraVideoViewer` and `AgoraVideoButtons`(optional) class inside your MaterialApp . The `AgoraVideoViewer` and `AgoraVideoButtons` class takes the object of `AgoraClient` as an arguement.

```dart
@override
Widget build(BuildContext context) {
  return MaterialApp(
    home: Scaffold(
      body: SafeArea(
        child: Stack(
            children: [
              AgoraVideoViewer(client: client),
              AgoraVideoButtons(client: client)            
            ],
        ),
      ),
    ),
  );
}
```

## Adding Video Streaming to your App 

The process is very similar for adding live video streaming to your app. Additionaly, you need to pass the the channel type and client role in the `AgoraChannelData` class which can be called from the `AgoraClient`.

```dart
final AgoraClient client = AgoraClient(
    agoraConnectionData: AgoraConnectionData( appId: "<--App Id-->", channelName: "test" ),
    enabledPermission: [ Permission.camera, Permission.microphone ],
    agoraChannelData: AgoraChannelData( channelProfile: ChannelProfile.LiveBroadcasting, clientRole: ClientRole.Broadcaster ),
  );
```

You can also change the many other channel properties using the `AgoraChannelData` class. Have a look at the documentation to [know more](https://pub.dev/documentation/agora_uikit/latest/models_agora_channel_data/AgoraChannelData-class.html).

## Token Server

Agora UIKit for Flutter automatically generates tokens for you such that you just have to provide the link to your deployed token server. Have a look at [this](https://www.agora.io/en/blog/how-to-build-a-token-server-using-golang/) guide to follow the steps on how to generate your own token server. This can be summarized in your `AgoraClient` class as:

```dart
final AgoraClient client = AgoraClient(
  agoraConnectionData: AgoraConnectionData(
    appId: '<--App Id--->',
    channelName: 'test',
    tokenUrl: 'https://example-agora-token-server.com'
  ),
  enabledPermission: [Permission.camera, Permission.microphone],
);
```

Optionally, you can also add UID, area code and/or a temporary token using the `AgoraConnectionData` class. Have look at the documentation to [know more](https://pub.dev/documentation/agora_uikit/latest/models_agora_connection_data/AgoraConnectionData-class.html). 

## Accesing Agora RtcEngineEventHandlers

You can access most of the event handlers provided by the Agora RTC Engine SDK by using the `AgoraEventHandlers` class inside your `AgoraClient`. You can use this class to execute a function as that event occurs during the call. 

```dart
final AgoraClient client = AgoraClient(
    agoraConnectionData: AgoraConnectionData( appId: "<--App Id-->", channelName: "test"),
    enabledPermission: [ Permission.camera, Permission.microphone ],
    agoraEventHandlers: AgoraEventHandlers(
      userJoined: (uid, elapsed) => print("USER JOINED: $uid"),
      userOffline: (uid, reason) => print("USER OFFLINE REASON $reason"),
    ),
  );
```

## Selecting a custom layout

`AgoraVideoViewer` is a customizable video class for local and remote views that adjusts dynamically as per the number of users in the channel. As of now, there are two default layouts `Grid` and `Floating`.

// Floating Layout
```dart
AgoraVideoViewer(
  client: client,
  layoutType: Layout.Floating,
),
```

// Grid Layout
```dart
AgoraVideoViewer(
  client: client,
  layoutType: Layout.Grid,
),
```

## Customizing Agora Video Layout

Features of the `AgoraVideoViewer` class include :
  - Adjust the UI dynamically as the user joins/leaves. 
  - Focus on the Active Speaker (Floating layout) 
  - Pin local/remote users to the main screen (Floating layout)
  - Show state of camera and microphone of local and remote users. 
  - Customize view that should be displayed when the remote video is turned off.

<p align="center">
  <img src="https://cdn-images-1.medium.com/max/1600/1*yQH4yB6A_A51amILegA4CQ.png" >
</p>

```dart
AgoraVideoViewer(
  client: client,
  layoutType: Layout.Floating,
  floatingLayoutContainerHeight: 100,
  floatingLayoutContainerWidth: 100,
  showNumberOfUsers: false,
  showAVState: true,
),
```

You can read more about the `AgoraVideoViewer` class in the [documentation](https://pub.dev/documentation/agora_uikit/latest/agora_uikit/AgoraVideoViewer-class.html).

## Choosing the Button Set

By default, all the buttons are added (enable/disable camera, switch camera, mute/unmute microphone). The set of buttons is created using the parameter `enabledButtons`. `enabledButtons` is a list of type BuiltInButtons. You can use `enabledButtons` method to remove any of the default button or change their order.

```dart
AgoraVideoButtons(
  enabledButtons: [
    BuiltInButtons.ToggleMic,
    BuiltInButtons.CallEnd,
    BuiltInButtons.SwitchCamera
  ],
)
```

## Customizing the Buttons Set

`AgoraVideoButtons` class is a completely customizable class to add, remove and customize the buttons in your layout. You can use the `extraButtons` method to provide a list of buttons that you want to add according to your styling.

```dart
AgoraVideoButtons(
  enabledButtons: [
    BuiltInButtons.ToggleMic,
    BuiltInButtons.CallEnd,
    BuiltInButtons.SwitchCamera
  ],
  extraButtons: [
    RawMaterialButton(
      onPressed: () {
        setState(() {
          isVisible = !isVisible;
        });
      },
      child: Container(
        padding: const EdgeInsets.all(12.0),
        decoration: BoxDecoration(
          shape: BoxShape.circle,
          color: isVisible ? Colors.white : Colors.blue),
          child: isVisible
              ? Icon(
                  Icons.visibility,
                  color: Colors.blue,
                  size: 20,
                )
              : Icon(
                  Icons.visibility_off,
                  color: Colors.white,
                  size: 20,
                ),
            ),
        )
    ],
)
```

<p align="center">
  <img src="https://cdn-images-1.medium.com/max/1600/1*Unz3f9YFqJj7-kD_sFoz4g.gif" >
</p>

To know about more customizations present in the `AgoraVideoButtons` class please refer to the [documentation](https://pub.dev/documentation/agora_uikit/latest/agora_uikit/AgoraVideoButtons-class.html).

## Cloud Recording

You can add cloud recording to your Agora UIKit by enabling the `cloudRecordingEnabled: true` parameter in the `AgoraVideoButtons` class. This will only work if you client is configured to include the `cloudStorageData`. You will need to create a customer ID and secret which you can [learn about here](https://docs.agora.io/en/video-calling/reference/manage-agora-account?platform=flutter#generate-a-customer-id-and-customer-secret). 

Currently only Google Cloud is supported, and you will need to have created a storage bucket in Google Cloud.

> Note: Cloud Recording uses UID 101, so if you are trying to record a call with a user with UID 101, they will be excluded from the recording. 

```dart
final AgoraClient client = AgoraClient(
  agoraConnectionData: AgoraConnectionData(
    appId: '<--App Id-->',
    channelName: 'test',
  ),
  cloudStorageData: CloudStorageData(
    customerKey: '<--RESTful Customer Key-->',
    customerSecret: '<--RESTful Customer Secret-->',
    cloudStorageProvider: CloudStorageProvider.googleCloud,
    bucketName: '<--Bucket Name-->',
    accessKey: '<--Access Key-->',
    secretKey: ''<--Secret Key-->'',
  ),
);
```

