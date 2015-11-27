MacPassHTTP is a port of the KeePassHTTP plugin to MacPass

## Using MacPassHTTP
Follow the Readme to build and install the MacPassHTTP plugin.

### Connecting remotely
By default, adding MacPassHTTP on MacPass also enables remote connections (Encrypted with a 256-bit AES key; [see here](https://github.com/pfn/keepasshttp/#security)). This connection is an HTTP connection on **port 19455**. Passifox/ChromeIPass have an "advanced settings" menu which will allow you to change the IP address and port to the appropriate setting. You can use the MacPassHTTP settings to customise the port.

<img width="588" src="https://raw.githubusercontent.com/MacPass/MacPassHTTP/31f462004b59da5a96d1dfb8fb872e41169d61ed/Documentation/Settings.png">

### Details
When your extension makes a connection with your database, MacPass will display a confirmation dialog on screen.  

<img width="532" src="https://raw.githubusercontent.com/MacPass/MacPassHTTP/31f462004b59da5a96d1dfb8fb872e41169d61ed/Documentation/Dialog.png">

Hit "Allow access!" to allow the connection between your extension and MacPass.

### Security
According to the [original plugin](https://github.com/pfn/keepasshttp/), KeePassHTTP transmissions are given 256-bit AES encryption, but the initial certificate exchange is done via an unencrypted connection. MacPass's authentication is done once, at the initial connection, by way of the aforementioned confirmation prompt.