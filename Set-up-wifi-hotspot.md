Based on tutorial here: [http://raspberry-at-home.com/hotspot-wifi-access-point/](http://raspberry-at-home.com/hotspot-wifi-access-point/)


```
sudo apt-get update
sudo apt-get install hostapd isc-dhcp-server iptables
```

sudo nano /etc/hostapd/hostapd.conf

```
interface=wlan0
ssid=WaterScopi3
hw_mode=g
channel=6
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=waterscope
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```

sudo nano /etc/default/hostapd
add
```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

sudo nano /etc/dhcp/dhcpd.conf
```
ddns-update-style none;
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;

subnet 10.0.0.0 netmask 255.255.255.0 {
  range 10.0.0.5 10.0.0.55;
  option broadcast-address 10.0.0.255;
  option routers 10.0.0.1;
  default-lease-time 600;
  max-lease-time 7200;
  option domain-name "local";
  option domain-name-servers 8.8.8.8, 8.8.4.4;
}

```

