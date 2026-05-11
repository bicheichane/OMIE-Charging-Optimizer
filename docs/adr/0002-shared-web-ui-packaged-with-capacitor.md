# Shared Web UI Packaged With Capacitor

The user interface will be built as a Shared Web UI that can be served locally by the Charging Controller and packaged into the Android App through a native shell such as Capacitor. This avoids maintaining separate web and Android interfaces while still allowing Android-only capabilities like silent FCM price updates, local credential storage, and cached away-from-home views. The Android app should package the UI rather than loading it live from the home controller, so it remains usable away from home.
