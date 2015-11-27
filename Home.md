MacPassHTTP is a port of the KeePass KeePassHTTP plugin to MacPass

## Using MacPassHTTP
Follow the Readme to build and install the MacPassHTTP plugin.

### Connecting remotely
By default, adding MacPassHTTP on MacPass also enables remote connections (Encrypted with a 256-bit AES key; [see here](https://github.com/pfn/keepasshttp/#security)). This connection is an HTTP connection on **port 19455**. Passifox/ChromeIPass have an "advanced settings" menu which will allow you to change the IP address and port to the appropriate setting. You can use the MacPassHTTP settings to customise the port.

### Details
When your extension makes a connection with your database, MacPass will display a confirmation dialog on screen.  
![Confirmation Dialog](http://i.imgur.com/muAM6jh.png)  
Hit "yes" to allow the connection between your extension and MacPass.

### Security
According to the [original plugin](https://github.com/pfn/keepasshttp/), KeePassHTTP transmissions are given 256-bit AES encryption, but the initial certificate exchange is done via an unencrypted connection. MacPass's authentication is done once, at the initial connection, by way of the aforementioned confirmation prompt.