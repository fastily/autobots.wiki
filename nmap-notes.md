Scan all ports, no ping (-Pn), no DNS resolution (-n, helps reduce scan time), scan all ports (--allports, including 9100)
```bash
nmap -n -Pn --allports -p 0-65535 127.0.0.1
```

Scan specific ports, no ping
```bash
nmap -Pn -p 80,443,555 127.0.0.1
```