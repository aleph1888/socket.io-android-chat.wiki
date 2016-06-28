To be worked on autumm 2016 -

NOTICE: **Moved to [another repository](https://notabug.org/aleph/socket.io-p2p-client-java) due techy args on [libre as in free software](http://libreboot.org/github/)!!!**

NOTICE: july 2016 [pchab Android RTC](https://github.com/pchab/AndroidRTC)!!!

Goal
--------------

Current goal is to add some extension to [socket.io-client-java](https://github.com/socketio/socket.io-client-java) just to parse [Javascript P2P client](https://github.com/aleph1888/socket.io-p2p). Same way as it is done in original.

Inspired also by [GleasonK-AndroidRTC](https://github.com/GleasonK/AndroidRTC) and [/questions/36829837/native-android-webrtc-application-development](http://stackoverflow.com/questions/36829837/native-android-webrtc-application-development) that leads to one year old [Introduction to WebRTC](https://tech.appear.in/2015/05/25/Introduction-to-WebRTC-on-Android/).

Official [chromium example](https://chromium.googlesource.com/external/webrtc/+/master/webrtc/examples/androidapp/).

WebRTC Client library
-------------------------
inbrowser => https://github.com/feross/simple-peer/blob/master/README.md
android => https://mvnrepository.com/artifact/io.pristine

```java
/*
http://stackoverflow.com/questions/36829837/native-android-webrtc-application-development/36917339#36917339
*/
compile 'io.pristine:libjingle:9694@aar'
```
Also official: [libjingle peerconnection](https://code.google.com/p/webrtc/).

Or consider to use native API such as [webrtc-build-scripts](https://github.com/pristineio/webrtc-build-scripts).

See nice tutorial on [Building a WebRTC Client for Android](http://simonguest.com/2013/08/06/building-a-webrtc-client-for-android/) blog post.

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
    public void onPeerStatusChanged(Peer peer) {
        Log.i("RTCListener", "OnPeerStatusChanged - " + peer.toString());
    }

    @Override
    public void onPeerConnectionClosed(Peer peer) {
        Log.i("RTCListener", "OnPeerConnectionClosed - " + peer.toString());
    }

    @Override
    public void onLocalStream(MediaStream localStream) {
        Log.i("RTCListener", "OnLocalStream - " + localStream.toString());
    }

    @Override
    public void onAddRemoteStream(MediaStream remoteStream, Peer peer) {
        Log.i("RTCListener", "OnAddRemoteStream - " + peer.toString());
    }

    @Override
    public void onRemoveRemoteStream(MediaStream remoteStream, Peer peer) {
        Log.i("RTCListener", "OnRemoveRemoteStream - " + peer.toString());
    }

    @Override
    public void onMessage(Peer peer, Object message) {
        Log.i("RTCListener", "OnMessage - " + message.toString());
    }

    @Override
    public void onDebug(RTCMessage message) {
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

org.webrtc stuff
--------------------------------

```java
import org.webrtc.AudioSource;
import org.webrtc.AudioTrack;
import org.webrtc.MediaConstraints;
import org.webrtc.MediaStream;
import org.webrtc.PeerConnection;
import org.webrtc.PeerConnectionFactory;
import org.webrtc.VideoCapturer;
import org.webrtc.VideoCapturerAndroid;
import org.webrtc.VideoRenderer;
import org.webrtc.VideoRendererGui;
import org.webrtc.VideoSource;
import org.webrtc.VideoTrack;

import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
import java.util.concurrent.ExecutionException;
```

InBrowser Javascript client demo
--------------------------------------
[socket.io-p2p example](https://github.com/socketio/socket.io-p2p/blob/master/examples/chat/src/index.js)

```javascript
var Socketiop2p = require('../../../index')
var io = require('socket.io-client')

function init () {
  var socket = io()
  var opts = {peerOpts: {trickle: false}, autoUpgrade: false}
  var p2psocket = new Socketiop2p(socket, opts, function () {
    privateButton.disabled = false
    p2psocket.emit('peer-obj', 'Hello there. I am ' + p2psocket.peerId)
  })

  // Elements
  var privateButton = document.getElementById('private')
  var form = document.getElementById('msg-form')
  var box = document.getElementById('msg-box')
  var boxFile = document.getElementById('msg-file')
  var msgList = document.getElementById('msg-list')
  var upgradeMsg = document.getElementById('upgrade-msg')

  p2psocket.on('peer-msg', function (data) {
    var li = document.createElement('li')
    li.appendChild(document.createTextNode(data.textVal))
    msgList.appendChild(li)
  })

  p2psocket.on('peer-file', function (data) {
    var li = document.createElement('li')
    var fileBytes = new Uint8Array(data.file)
    var blob = new window.Blob([fileBytes], {type: 'image/jpeg'})
    var urlCreator = window.URL || window.webkitURL
    var fileUrl = urlCreator.createObjectURL(blob)
    var a = document.createElement('a')
    var linkText = document.createTextNode('New file')
    a.href = fileUrl
    a.appendChild(linkText)
    li.appendChild(a)
    msgList.appendChild(li)
  })

  form.addEventListener('submit', function (e, d) {
    e.preventDefault()
    var li = document.createElement('li')
    li.appendChild(document.createTextNode(box.value))
    msgList.appendChild(li)
    if (boxFile.value !== '') {
      var reader = new window.FileReader()
      reader.onload = function (evnt) {
        p2psocket.emit('peer-file', {file: evnt.target.result})
      }
      reader.onerror = function (err) {
        console.error('Error while reading file', err)
      }
      reader.readAsArrayBuffer(boxFile.files[0])
    } else {
      p2psocket.emit('peer-msg', {textVal: box.value})
    }
    box.value = ''
    boxFile.value = ''
  })

  privateButton.addEventListener('click', function (e) {
    goPrivate()
    p2psocket.emit('go-private', true)
  })

  p2psocket.on('go-private', function () {
    goPrivate()
  })

  function goPrivate () {
    p2psocket.useSockets = false
    upgradeMsg.innerHTML = 'WebRTC connection established!'
    privateButton.disabled = true
  }
}

document.addEventListener('DOMContentLoaded', init, false)
```

Building plan
----------------------------------
By forking [IOSocket](https://github.com/socketio/socket.io-client-java/blob/master/src/main/java/io/socket/client/Socket.java) on regular Socket-p2p-library folder [client](https://notabug.org/aleph/socket.io-p2p-client-java/src/master/src/main/java/io/socket/client) we will map properties and events. This journey should path very close to [WebRtcClient.java](https://github.com/pchab/AndroidRTC/blob/android-studio/webrtc-client/src/main/java/fr/pchab/webrtcclient/WebRtcClient.java) and [PeerConnectionParameters.java](https://github.com/pchab/AndroidRTC/blob/android-studio/webrtc-client/src/main/java/fr/pchab/webrtcclient/PeerConnectionParameters.java).

So see you on the road!