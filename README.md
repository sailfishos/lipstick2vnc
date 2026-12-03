# A vncserver for Sailfish devices
Don't install this package if you care about security. There is no protection in this VNC server.

## Build in Sailfish OS SDK for an armv7hl device
* you need libVNCServer in the SDK, follow the instructions in the [libVNCServer README](https://github.com/mer-qa/libvncserver/blob/master/README.md)

* Check out the code (if not done already)
```
git clone https://github.com/mer-qa/lipstick2vnc.git
```

* Start the Sailfish OS SDK Qt-Creator and open the file ```lipstick2vnc.pro```

* In kit selection make sure you enable **MerSDK-SailfishOS-armv7hl**

* In the build settings (on the left side, the Sailfish OS icon above the *play* button) configure **MerSDK-SailfishOS-armv7hl** -> **Release** -> **Deploy By Building An RPM Package**

* In the **Build** menu choose **Deploy All**, the created RPM file can now be installed on the device

## Run on device
*Systemd* ensures that the VNC server is launched when a client connects. So its logs go into the *systemd journal*. To spare resources the VNC server just runs while clients are connected.

By default the server listens on a local Unix socket only, `$XDG_RUNTIME_DIR/vnc.sock` (`/run/user/100000/vnc.sock`), which only the session user can open. Reach it from a computer through an SSH tunnel, for example:
```
ssh -L 5900:/run/user/100000/vnc.sock defaultuser@<device>
```
and point the VNC client at localhost:5900.

To listen on TCP port 5900 instead, as user (not **root**):
```
systemctl --user mask --now vnc.socket
systemctl --user enable --now vnc-tcp.socket
```
There is no authentication! So TCP connections are just accepted from loopback and the usb network. So e.g. on Jolla phone you have to enable developer mode and when asked choose "Developer mode", default ip address is then 192.168.2.15 to connect to with the VNC client.

## Debug on device
If you want to run the server in the foreground, to follow any output, you need to stop the *systemd* socket listener, see below.

For all these commands you must be user, not **root**.

To verify the *systemd* socket listener is active:
```
systemctl --user status vnc.socket
```

To restart the *systemd* socket listener:
```
systemctl --user stop vnc.socket
systemctl --user start vnc.socket
```

To stop the *systemd* socket listener:
```
systemctl --user stop vnc.socket
```

To start the *systemd* socket listener:
```
systemctl --user start vnc.socket
```

Follow log entries in the *systemd* journal, just for the VNC server, run this as **root**:
```
journalctl -f -a /usr/bin/lipstick2vnc
```

Verify if the server is running (just running/active when a client is connected):
```
systemctl --user status vnc.service
```
