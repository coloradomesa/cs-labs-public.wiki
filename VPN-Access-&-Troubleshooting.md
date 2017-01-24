We have VPN configurations hosted on the main [CRL website](https://crl.coloradomesa.edu). The protocol is OpenVPN, and works with windows/mac/linux/ios/android. Standard "openvpn connect" (file ends in .ovpn) configurations should work with TunnelBlick on OSX, OpenVPN Connect on ios/android and linux. Windows has an installer that installs OpenVPN GUI which can be launched and stays in the system tray for easy and quick connections. 

The location of the VPN configs is the third menu from the left on the nav bar (or 3rd link down on mobile). Expand the menu and select the download appropriate for your platform. Install it, connect it, and enter your domain credentials. 

If you are having any issues, make sure the local network you are on *before* connecting the VPN does NOT match any one of these subnets: 
- 172.16.0.0/16
- 172.18.0.0/16
- 172.19.0.0/16
- 172.20.0.0/16
(i.e. make sure the ip address on your LAN adapter does not fall within these subnets)
Also make sure you are an administrator on the computer or have administrative rights.