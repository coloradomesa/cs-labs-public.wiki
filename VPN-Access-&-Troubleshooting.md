We have VPN configurations hosted on the main [CRL website](https://crl.coloradomesa.edu). The protocol is OpenVPN, and works with windows/mac/linux/ios/android. Standard "openvpn connect" (file ends in .ovpn) configurations should work with TunnelBlick on OSX, OpenVPN Connect on ios/android and linux. Windows has an installer that installs OpenVPN GUI which can be launched and stays in the system tray for easy and quick connections. 

The location of the VPN configs is the third menu from the left on the nav bar (or 3rd link down on mobile). Expand the menu and select the download appropriate for your platform. Install it, connect it, and enter your domain credentials. 

If you are having any issues, make sure the local network you are on *before* connecting the VPN does NOT match any one of these subnets: 
- 172.16.0.0/16
- 172.18.0.0/16
- 172.19.0.0/16
- 172.20.0.0/16
(i.e. make sure the ip address on your LAN adapter does not fall within these subnets)
Also make sure you are an administrator on the computer or have administrative rights.

## Setup OpenVPN on Ubuntu 16.04
1. ``$ sudo apt-get install openvpn network-manager-openvpn network-manager-openvpn-gnome``
2. Download the openvpn NetworkManager configuration from: https://crl.coloradomesa.edu/wp-content/2017/01/CS-ServerRoom(openvpn).conf
3. Edit your network connections in ubuntu using the Network Manager applet (wifi/lan icon on system tray)
4. Add new connection -> "Import a Saved VPN Connection"
5. Advanced... -> TLS Authentication -> Key Direction -> "1"
6. Fill out username and password
7. Save configuration
8. Click on Network manager applet in system tray again: VPN Connections -> "CS-ServerRoom(openvpn)"
9. You should now be connected!

## Setup on Windows (vista and newer)
1. Download installer from https://crl.coloradomesa.edu/wp-content/2017/01/pfSense-udp-1194-install.exe
2. Run installer
3. Open start menu, search for "OpenVPN GUI", launch it.
4. Right click on OpenVPN Icon in system tray, click connect