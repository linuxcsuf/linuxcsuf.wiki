NetworkManager is good at figuring out the correct network settings most of the time, but sometimes you may have to configure the network by hand. (Make sure NetworkManager is terminated before you attempt the following steps.)

# Identifying your network interfaces

To see the status of your network interfaces, open a Terminal and run `ifconfig`. Below is an example output. (All the examples on this page assume your Ethernet interface is `eth0` and your Wi-Fi interface is `wlan0`.)

```
$ ifconfig
eth0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 2c:41:38:0f:44:77  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 120  bytes 8800 (8.5 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 120  bytes 8800 (8.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.12  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::8ea9:82ff:fea2:c06c  prefixlen 64  scopeid 0x20<link>
        ether 8c:a9:82:a2:c0:6c  txqueuelen 1000  (Ethernet)
        RX packets 15127  bytes 14076032 (13.4 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 8961  bytes 1392428 (1.3 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

An interface can be "up" (active) or "down" (inactive). For example, type `ifconfig eth0 up` to make the `eth0` interface active.

# Changing the MAC address

If you need to change the MAC address on an interface, use the following sequence of commands (this example changes the `eth0` MAC to `aa:bb:cc:11:22:33`):

```
ifconfig eth0 down
ifconfig eth0 hw ether aa:bb:cc:11:22:33
ifconfig eth0 up
```

# Wi-Fi authentication

You can use the [wpa_supplicant](https://w1.fi/wpa_supplicant/) daemon to authenticate to a WPA, WPA2, or other type of secured network.

Create a file named `wpa_supplicant.conf` (this can be in any convenient directory) and open it in your favorite text editor. Below are some example configurations; feel free to tweak them as needed. Lines starting with `#` are comments, and wpa_supplicant skips past them.

```
# Configuration file for a typical WPA/WPA2 home network
ctrl_interface=/var/run/wpa_supplicant
network={
# Enter your Wi-Fi network's SSID inside the quotes
   ssid="example_name"
   scan_ssid=1
   key_mgmt=WPA-PSK
# Enter your Wi-Fi password inside the quotes
   psk="example_password"
}
```

```
# Configuration file for the "eduroam" Wi-Fi used by CSUF students and faculty
ctrl_interface=/var/run/wpa_supplicant
network={
   ssid="eduroam"
   scan_ssid=1
   key_mgmt=WPA-EAP
   pairwise=CCMP TKIP
   group=CCMP TKIP
   eap=PEAP
# Enter your email and password inside the quotes
   identity=""
   password=""
   phase1="peapver=0"
   phase2="auth=MSCHAPV2"
}
```

After you have saved your configuration file, point your Terminal to the same directory as the configuration file, and run the following command:

`wpa_supplicant -B -i wlan0 -c wpa_supplicant.conf`

If all goes well, you can now proceed to the next section.

# Obtaining an IP address

If your network supports DHCP, it's easy to get an IP address. In your Terminal, type `dhcpcd wlan0` to request an IP address on the `wlan0` interface. Run `ifconfig wlan0` to verify that the connection is working.

You can also set a static IP, provided that it is available on your local network. For example:

`ifconfig eth0 192.168.1.2 netmask 255.255.255.0`

When setting a static IP, you may need to manually add routing rules. For example:

`route add default gw 192.168.1.1`

# More information

SystemRescueCd has a very comprehensive [networking guide](http://www.system-rescue-cd.org/Sysresccd-Guide-EN-Networking).

TODO:
* add `ip` commands (`ifconfig` is deprecated)