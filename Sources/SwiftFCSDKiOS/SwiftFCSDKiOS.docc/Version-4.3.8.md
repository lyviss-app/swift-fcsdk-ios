# Version 4.3.8

This article describes changes in version 4.3.8 of FCSDKiOS

## Overview

Version 4.3.8 has the following changes

- Calls recover after a network change
- The SDK reconnects by itself when the connection to the server fails
- Fixed hold, resume and ending a call during a network change
- `didStartSession` is raised once per `startSession` call
- Fixed a crash when starting calls on iOS 26

## FCSDKiOS Changelog

#### Network changes
Calls recover when the device changes networks, for example from Wi-Fi to mobile data or from one Wi-Fi network to another.

When the connection to the server fails, the SDK now reconnects by itself, with or without `triggerReconnect`, and the call continues. Audio and video come back after a network change during a call (ICE restart), instead of the call ending.

---

#### Fixes
- Fixed calls staying connected on the other party's side when the call was ended while the network was changing.
- Fixed hold and resume being lost during a network change, which left the call frozen.
- Fixed calls staying open on the device after the server had ended them during a long network outage. The call now ends as soon as the connection is back, and the app receives `didReceiveCallFailure`.
- Fixed `didStartSession` being raised again after a reconnect, which made apps that create the call in `didStartSession` place a second call.
- Fixed a crash when starting calls on iOS 26: the session could be reported as started twice, which started two calls at once and caused a camera setup error. This version also includes the camera and call teardown fixes from 4.3.6-2 to 4.3.6-5, and the SDK now logs its correct version.
- Improved how connections are replaced when reconnecting on iOS 26 and later.

---

#### Notes for integrators
No API changes.

**Network reachability**
- Keep calling `setNetworkReachable(_:)` when the network is lost or comes back.
- `setNetworkReachable(false)` closes the connection and pauses reconnecting.
- `setNetworkReachable(true)` reconnects straight away.

**ACBUCDelegate**
- `didStartSession(_ uc: ACBUC)` is raised once per `startSession` call. After a reconnect, the app receives `didReestablishConnection(_ uc: ACBUC)` instead.
- Because the SDK now reconnects on its own, `uc(_ uc: ACBUC, willRetryConnection attemptNumber: Int, in delay: TimeInterval)` and `didReestablishConnection(_ uc: ACBUC)` are raised more often, including when the device switches networks.
