# General Setup

## Update and Install Software
We need openvpn, easyrsa, bridge utils
```
Sudo apt update && sudo apt upgrade
sudo apt install openvpn easy-rsa bridge-utils
```

## Create Bridge
eth0 is whatever your main nic is. Replace eth0 with whatever your nic is

We are making a bridge and giving it an ip so we can attach many nics to it, all the vpn clients and the server itself
```
sudo ip link add name br0 type bridge
sudo ip link set dev eth0 master br0
sudo ip link set dev br0 up
sudo ip addr flush dev eth0
```

Give bridge IP you want vpn server to have on your network
```
sudo ip addr add 192.168.1.80/24 dev br0
sudo ip link set dev eth0 up
```

Fix routing table, add defualt gateway
```
sudo ip route add default via 192.168.1.1 dev br0
```

you should now have a fully working network the vpn server, but now our ip is assigned to bridge not eth0.

if you cannot get out to the internet on your VPN server at this point, fix it.

## Enable ipv4 forwarding 
edit `/etc/sysctl.conf`

set `net.ipv4.ip_forward=1`

Reload config
```
sudo sysctl -p
```

## Follow rsa_setup.md instructions
Read the [rsa_setup.md](rsa_setup.md) file to create server certs and move them to: `/etc/openvpn/` You should have:  
```
/etc/openvpn/ca.crt
/etc/openvpn/dh.pem
/etc/openvpn/<server-name>.crt
/etc/openvpn/<server-name>.key
```

The clients certs will be used to fill out example_client_file.opvn for each user later.


## Create bridge_up script
Because we are using tap we need to make a shell script to bring up and attach to brdige. Create a file `/etc/openvpn/bridge_up.sh` with these contents:
```
#!/bin/sh
ip link set dev tap0 up
ip link set dev tap0 master br0
```

make it executable with `chmod +x ./bridge_up.sh`

## Copy Example server.conf
copy the example_server.conf to openvpn directory and edit it's setting for your network
```
cp example_server.conf /etc/openvpn/server.conf
nano /etc/openvpn/server.conf
```

## Create Client File
Make a copy of the example_client_file.opvn and edit it with your relevant details. Move this client file to a test machine outside of your home network.

## Open ports
open port on vpn server
```
sudo ufw allow <chosen-port>/udp
```

open ports on your router pointing to openvpn server.


## Test Server
run `openvpn --config /path/to/config.conf` to start server

attempt to connect on another computer outside of your network via openvpn client (v2) using a crafted opvn file. If it fails, revisit config until it works.

**CLIENTS NEED TO USE OPENVPN CLIENT V2 -- V3 REMOVES TAP SUPPORT**

## Make Service Permanent
`systemctl status openvpn` -- this is a dummy umbrella systemd unit that doesn't do anything. To make permanent we need to know the name of our config file (/etc/openvpn/server.conf). Use this command to create/enable this config in it's own systemd unit
```
systemctl enable --now openvpn@server.service
#where "@server" is the name of the config file (server.conf)
```
You can now start/stop/enable/disable the service
```
systemctl stop openvpn@server.service
systemctl start openvpn@server.service
```





# Example Folder Structure
example of finished folder structure
```
root@vpn:/etc/openvpn# ls
bridge_up.sh  ca.crt  crl.pem  dh.pem  easy-rsa  server.conf  ta.key  <server-name>.crt  <server-name>.key
```
