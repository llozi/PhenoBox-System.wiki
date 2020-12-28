# Signalling Lamp Color Codes

| Color | State | Meaning | Mitigations |
| ----- | ----- | ------- | ----------- |
| Green | Solid | Ready   | |
| Blue  | Solid | Working | |
| Orange| Solid | Unable to read QR code| Ensure QR code faces camera and is clean and visible |
| Red   | Solid | Unable to upload picture| Check server status.|
| Red   | Solid | Unable to load data from server| Check server status.|
| Red   | Solid | Unable to authenticate to server| Check server status.|
| Red   | Solid | Unable to create snapshot on server| Check server status.|
| Red   | Solid | Unable to connect to server| Check connection to server. Check server status.|
| Orange; Blue | Blinking; Blinking | Door was opened unexpectedly | Close door and start again.|
| Orange | Blinking | Unable to capture image | Check camera focus settings. Restart camera|
| Orange | Blinking | Unable to Connect to camera | Check connection to camera. Restart camera.|
| Orange | Blinking | Unable to retrieve image from camera | Check connection to camera. Restart Camera.|
| Blue | Blinking | Plant already processed for current timestamp | Complete current timestamp|
| Green; Blue | Blinking; Blinking | Shutting down | Wait|

