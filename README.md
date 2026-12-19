# ELEW

## Android voice and video calls

The APK build workflows include Android microphone and camera permissions. Calls
use a shared OpenRelay TURN service as a fallback for networks that block direct
WebRTC connections. The shared relay is intended for testing and is not a
production service; use TURN credentials from a dedicated provider for a
production deployment. Rebuild the APK after changing call configuration.