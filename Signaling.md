# Signalling Lamp Color Codes

| Color | State | Meaning | Mitigations |
| ----- | ----- | ------- | ----------- |
| &#x1F7E9; Green | Solid | Ready   | |
| &#x1F7E6; Blue  | Solid | Working | |
| &#x1F7E7; Orange| Solid | Unable to read QR code| Ensure QR code faces camera and is clean and visible |
| &#x1F7E7; Orange | Blinking | Unable to capture image<br/>Unable to Connect to camera<br/>Unable to retrieve image from camera | Check camera focus settings<br/>Check connection to camera<br/>Restart camera|
| &#x1F7E5; Red   | Solid | Unable to upload picture<br/>Unable to load data from server<br/>Unable to authenticate to server<br/>Unable to create snapshot on server<br/>Unable to connect to server| Check server status<br/>Check connection to server|
| &#x1F7E7; Orange;<br/>&#x1F7E6; Blue | Blinking;<br/>Blinking | Door was opened unexpectedly | Close door and start again.|
| &#x1F7E6; Blue | Blinking | Plant already processed for current timestamp | Complete current timestamp|
| &#x1F7E9; Green;<br/>&#x1F7E6; Blue | Blinking;<br/>Blinking | Shutting down | Wait|

