To set up eduroam for Raspberry Pi

sudo nano /etc/network/interfaces

```
allow-hotplug wlan0
ifance wlan0 inet manual
 wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
network={
ssid="eduroam"
scan_ssid=1
key_mgmt=WPA-EAP
pairwise=CCMP TKIP
group=CCMP TKIP
eap=PEAP
identity="@cam.ac.uk"
password="xxxxxxxxx"
}
```