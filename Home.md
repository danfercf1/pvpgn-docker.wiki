sudo ip addr flush dev lo:10
sudo ifup lo:10

auto lo:10
iface lo:10 inet static
address 181.114.74.176
netmask 255.255.255.0
dns-nameservers 8.8.8.8

sudo service networking restart