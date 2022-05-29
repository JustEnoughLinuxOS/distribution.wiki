# Using WireGuard VPN
JELOS now supports WireGuard VPN, which allows to connect securely to your local network securely from any place in the word. Since game streaming becomes more popular, it allows playing AAA games streamed over the internet from your home computer on your console while traveling.

## Configuring WireGuard VPN in JELOS
Typically the configuration includes copying your config file into the device and then enabling WireGuard VPN in Emulation Station Network Settings menu.

### WireGuard Config
JELOS uses standard WireGuard config file format. The file is typically provided by your VPN provider. If you want to host your own VPN Server on your local network, there are plenty of tutorials available online.

Currently only the single connection is supported. The WireGuard config file must be placed in the known location - `/storage/.config/wireguard/wg0.conf`. Please use SSH or Samba to create the file there.

Don't forget to restart emulation station to pick up the changes.

Sample `wg0.conf` file
```
[Interface]
PrivateKey = <your private key>
Address = 10.111.10.2/24

[Peer]
PublicKey = <server public key>
AllowedIPs = 0.0.0.0/0
Endpoint = <server>:<port>
```
> Note: "DNS" option is not yet supported in the config. Please remove line starting with "DNS" from your config file.

### Enabling WireGuard connection
Emulation Station now has new menu item toggle to enable or disable WireGuard VPN connection. Use it turn connection on or off.

> Note: make sure that wireguard config file is present on the device, see the section above. The menu option is only available when config file is present.

Connect to configured VPN server
* Press "start" button to go into Emulation Station Main Menu
* Select Network Settings submenu
* Select "Wireguard VPN" and turn it on
* Select "Back" button to exit setting dialog
* WireGuard VPN should be connected
Disconnect from configured VPN server
* Press "start" button to go into Emulation Station Main Menu
* Select Network Settings submenu
* Select "Wireguard VPN" and turn it off
* Select "Back" button to exit setting dialog
* WireGuard VPN should be disconnected
## Troubleshooting
### Diagnostics
Sometimes the tunnel doesn't establish successfully. The following commands can useful to diagnose issues.

The commands below should be executed on the device using SSH shell access.

```
# Check the status of active tunnels.
# You should see the connection statistics.
wg show
```
```
# Check my public ip address
curl ifconfig.co -4
```
```
# Bring tunnel up
wg-quick up /storage/.config/wireguard/wg0.conf
```
```
# Bring tunnel down
wg-quick down /storage/.config/wireguard/wg0.conf
```
### Links
WireGuard homepage [link](https://www.wireguard.com/)
WireGuard is also supported in ConnMan VPN plugin using ssh command line [link](https://wiki.libreelec.tv/configuration/wireguard)