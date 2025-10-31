# RSA Setup
#commands used to generate PKI stuff for openvpn

## Setup rasy-rsa
```
make-cadir /etc/openvpn/easy-rsa
cd /etc/openvpn/easy-rsa/
./easyrsa init-pki
 ``` 

## Build ca
./easyrsa build-ca

## Create Server Certs
make server certs, copy them to /etc/openvpn
```
./easyrsa gen-req <server-name> nopass
./easyrsa gen-dh
./easyrsa sign-req server <server-name>
cp ./pki/dh.pem pki/ca.crt ./pki/issued/<server-name>.crt ./pki/private/<server-name>.key /etc/openvpn/
```



## Generate Client Certs
```
./easyrsa gen-req <username> nopass
./easyrsa sign-req client <username>
```
files are created in `./pki/issued/<username>.crt` and `./pki/private/<username>.key`


## Generate TLS Key
```
cd /etc/openvpn
sudo openvpn --genkey secret ta.key
```
this puts a `ta.key` in `/etc/openvpn`. 
This same key is used in both `server.conf` and in each opvpn client file 


## Revoke cert
revoke cert
```
./easyrsa revoke <username>
```
generate crl and copy to /etc/openvpn

```
./easyrsa gen-crl
cp pki/crl.pem /etc/openvpn/crl.pem
```
Make sure CRL is used in `/etc/openvpn/server.conf`
```
crl-verify /etc/openvpn/crl.pem # used to revoke issued certs
```

