# Local Controller With Optional Read-Only Push

The charging authority lives in a local Charging Controller running on the home network, not in the Android app or a cloud service, so threshold decisions continue even when phones are away or sleeping. The Android app may receive optional FCM Read-Only Push Sync for Displayed Price data, but all Control Changes require direct authenticated Controller Reachability. This keeps charging control local-first while still making away-from-home price charts fresher when push delivery is available.
