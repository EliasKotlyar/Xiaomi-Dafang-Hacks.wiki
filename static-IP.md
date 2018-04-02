Just include something like<br><br>
`killall udhcpc`<br>
`ifconfig wlan0 192.168.180.102 netmask 255.255.255.0`<br>
`route add default gw 192.168.180.1`<br>
`echo "nameserver 192.168.180.1" > /tmp/resolv.conf `<br><br>
in run.sh<br><br>