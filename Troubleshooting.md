Frequently Requested Troubleshooting.

## Install/Update Issue

If you install/update our Cloud Firestore palette and already have our RTDB palette installed, npm may install the Config Node package in the wrong location. When Node-RED restarts, the old Config Node will be loaded and cause a whole bunch of issues.

To resolve this, run the following command:

```bash
cd ~/.node-red
npm update --omit=dev
```