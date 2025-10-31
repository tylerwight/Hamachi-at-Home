# Hamachi at Home
These are basic instructions how to to setup a VPN server on your home network that lets clients join and be part of your LAN. Similar (but not the same) as making "your own hamachi" at home. This is specifically to play old PC games that really require LAN.
- Some very old PC games don't let you pick an IP to join and just scan the local subnet to find games, so you NEED to use LAN. 
- Some of these games even randomize which port they listen on, so even if you can enter an IP opening ports can be a pain or not work at all.
-  This ia a TAP based layer 2 VPN where when clients join they will behave as if they are very literally on the same LAN network, not just routing layer 3 through it. Allowing some very old PC games to be played loal
- This will work for all LAN based games/software

**Please be careful with this and turn it off when you aren't using it** -- This give explicit access to your local network which is dangerous. Turn it off and close your ports when it's not in use

## Steps 
1. Get a linux server on your network. This guide uses ubuntu 24.04 server edition 
2. Follow the [general_setup.md](general_setup.md) guide in this repo to setup the server
3. Create client opvn files for your users (info in general_setup.md) and provide them to users
4. Users install openvpn client (V2.x, v3 will not work), then connect with opvn files
5. While they are connected they are both part of their own LAN and now your LAN as well.