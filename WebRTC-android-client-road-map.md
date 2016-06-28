WebRTC Client library
-------------------------
inbrowser => https://github.com/feross/simple-peer/blob/master/README.md
android => http://mvnrepository.com/artifact/io.pristine/libjingle_peerconnection/7113

```java
compile 'io.pristine:libjingle:9694@aar'
```

WebRTC generic events interface
------------------------------------
```java
public class RTCListener {
   
 @Override
    public void onCallReady(String callId) {
        Log.i("RTCListener", "OnCallReady - " + callId);
    }

    @Override
    public void onConnected(String userId) {
        Log.i("RTCListener", "OnConnected - " + userId);
    }

    @Override
    public void onPeerStatusChanged(PnPeer peer) {
        Log.i("RTCListener", "OnPeerStatusChanged - " + peer.toString());
    }

    @Override
    public void onPeerConnectionClosed(PnPeer peer) {
        Log.i("RTCListener", "OnPeerConnectionClosed - " + peer.toString());
    }

    @Override
    public void onLocalStream(MediaStream localStream) {
        Log.i("RTCListener", "OnLocalStream - " + localStream.toString());
    }

    @Override
    public void onAddRemoteStream(MediaStream remoteStream, PnPeer peer) {
        Log.i("RTCListener", "OnAddRemoteStream - " + peer.toString());
    }

    @Override
    public void onRemoveRemoteStream(MediaStream remoteStream, PnPeer peer) {
        Log.i("RTCListener", "OnRemoveRemoteStream - " + peer.toString());
    }

    @Override
    public void onMessage(PnPeer peer, Object message) {
        Log.i("RTCListener", "OnMessage - " + message.toString());
    }

    @Override
    public void onDebug(PnRTCMessage message) {
        Log.i("RTCListener", "OnDebug - " + message.getMessage());
    }
}
```

Manifest
--------------------

```xml
    <!-- WebRTC Dependencies -->
    <uses-feature android:name="android.hardware.camera" />
    <uses-feature android:name="android.hardware.camera.autofocus" />
    <uses-feature
        android:glEsVersion="0x00020000"
        android:required="true" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
```

VideoChat Activity layout
-------------------------------

```xml
<!-- res/layout/activity_video_chat.xml -->
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools" 
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="me.pntutorial.pnrtcblog.VideoChatActivity">

    <android.opengl.GLSurfaceView
        android:id="@+id/gl_surface"
        android:layout_height="match_parent"
        android:layout_width="match_parent" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_margin="10dp"
        android:text="END"
        android:onClick="hangup"
        />
</RelativeLayout>
```