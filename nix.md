# Useful *nix commands

## nmap
Scan all ports, no ping (-Pn), no DNS resolution (-n, helps reduce scan time), scan all ports (--allports, including 9100)
```bash
nmap -n -Pn --allports -p 0-65535 127.0.0.1
```

Scan specific ports, no ping
```bash
nmap -Pn -p 80,443,555 127.0.0.1
```

## smb
To create a new SMB user, or to change the password of an existing user:

```bash
smbpasswd -a USERNAME_TO_CREATE_OR_CHANGE
```

## VirtualBox
To allow shared folders in Virtualbox with an Ubuntu guest, run
```bash
sudo adduser $( whoami ) vboxsf
```
on the Ubuntu guest.

## ssh-keygen
Generate a new rsa private/public key pair.

```bash
ssh-keygen -t rsa -b 8192 -C "DESCRIPTION_HERE"
```