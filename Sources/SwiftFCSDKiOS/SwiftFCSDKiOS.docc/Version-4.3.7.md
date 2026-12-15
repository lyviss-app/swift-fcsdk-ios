# Version 4.3.7

This article describes changes in version 4.3.7 of FCSDKiOS

## Overview

Version 4.3.7 has the following changes

- Built and tested with the iOS 26 SDK
- `ACBMediaDirection.sendOnly` is deprecated
- Updated WebSocket transport
- Updated privacy manifest

## FCSDKiOS Changelog

#### iOS 26 SDK
FCSDKiOS is now built with the iOS 26 SDK, and its tests pass on iOS 26.

The SDK binary is now built with a deployment target of iOS 14 (previously iOS 12). For the supported iOS versions, see the [Technical Reference](https://support.lyviss.com/technical/technical-reference-english/) on the Live Assist Reseller Portal.

---

#### Deprecated

**ACBMediaDirection**
- `sendOnly` is deprecated and will be removed in a future version. Use `sendAndReceive` instead.

---

#### WebSocket transport
The SDK now uses an updated version of the WebSocket transport layer. No changes are needed in your application.

---

#### Privacy manifest
The privacy manifest (`PrivacyInfo.xcprivacy`) has been updated:
- Collected data: diagnostic data, used for app functionality only. It is not linked to the user and is not used for tracking.
- Accessed APIs: `UserDefaults`, reason `CA92.1`.
