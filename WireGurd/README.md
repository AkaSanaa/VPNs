# WireGuard VPS to Home Server Port Forwarding

## 1. Install WireGuard (Both Machines)
```bash
sudo apt update
sudo apt install wireguard
```

## 2. Generate Keys and Base Config (Both Machines)
You can change `wg0` to another interface name if needed.

```bash
(umask 077 && printf "[Interface]\nPrivateKey = " | sudo tee /etc/wireguard/wg0.conf > /dev/null)
wg genkey | sudo tee -a /etc/wireguard/wg0.conf | wg pubkey | sudo tee /etc/wireguard/publickey
```

## 3. Configure `/etc/wireguard/wg0.conf`

### VPS (Server)
```ini
[Interface]
PrivateKey = <paste VPS private key here>
ListenPort = 55107
Address = 192.168.4.1

[Peer]
PublicKey = <paste home server public key here>
AllowedIPs = 192.168.4.2/32
```

### Home Server
```ini
[Interface]
PrivateKey = <paste home server private key here>
Address = 192.168.4.2

[Peer]
PublicKey = <paste VPS public key here>
AllowedIPs = 192.168.4.1/32
Endpoint = <paste VPS public IPv4 here>:55107
PersistentKeepalive = 25
```

## 4. Enable IP Forwarding (VPS Only)
Do **not** apply these forwarding changes on the home server.

Edit `/etc/sysctl.conf`:
```ini
net.ipv4.ip_forward = 1

# Optional: uncomment for IPv6 forwarding
# net.ipv6.conf.all.forwarding = 1
```

Apply settings:
```bash
sudo sysctl -p
sudo sysctl --system
```

## 5. Start and Test the Tunnel (Both Machines)
```bash
sudo systemctl start wg-quick@wg0
sudo systemctl enable wg-quick@wg0
```

Test connectivity:
```bash
# From VPS to home server
ping 192.168.4.2

# From home server to VPS
ping 192.168.4.1
```

## 6. iptables Setup (VPS Only)
Replace `eth0` with your VPS public interface name (check with `ip a`).

```bash
# Default drop for forwarded traffic
sudo iptables -P FORWARD DROP

# Allow new HTTP/HTTPS traffic from public interface to WireGuard
sudo iptables -A FORWARD -i eth0 -o wg0 -p tcp --syn --dport 80 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o wg0 -p tcp --syn --dport 443 -m conntrack --ctstate NEW -j ACCEPT

# Allow established/related return traffic
sudo iptables -A FORWARD -i wg0 -o eth0 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# DNAT HTTP/HTTPS to home server over WireGuard
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j DNAT --to-destination 192.168.4.2
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j DNAT --to-destination 192.168.4.2

# SNAT return traffic
sudo iptables -t nat -A POSTROUTING -o wg0 -p tcp --dport 80 -d 192.168.4.2 -j SNAT --to-source 192.168.4.1
sudo iptables -t nat -A POSTROUTING -o wg0 -p tcp --dport 443 -d 192.168.4.2 -j SNAT --to-source 192.168.4.1
```

## 7. Persist iptables Rules (VPS Only)
```bash
sudo apt install netfilter-persistent iptables-persistent
sudo netfilter-persistent save
sudo systemctl enable netfilter-persistent
```

## 8. Extra Port Forwarding Examples (UDP / Game Ports)
```bash
# Game port (UDP 45994)
sudo iptables -t nat -A PREROUTING -p udp --dport 45994 -j DNAT --to-destination 192.168.4.2:45994
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 45994 -j ACCEPT

# Query port (UDP 27015)
sudo iptables -t nat -A PREROUTING -p udp --dport 27015 -j DNAT --to-destination 192.168.4.2:27015
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 27015 -j ACCEPT

# RCON port (UDP 27020)
sudo iptables -t nat -A PREROUTING -p udp --dport 27020 -j DNAT --to-destination 192.168.4.2:27020
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 27020 -j ACCEPT

# Extra game port (UDP 7777)
sudo iptables -t nat -A PREROUTING -p udp --dport 7777 -j DNAT --to-destination 192.168.4.2:7777
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 7777 -j ACCEPT

# Masquerade outgoing traffic
sudo iptables -t nat -A POSTROUTING -j MASQUERADE
```

> Warning: Remember to port-forward to the WireGuard IP (`192.168.4.2`) or route from the WireGuard IP to your local service IP as needed, and double-check that you don't lock yourself out of SSH when changing `FORWARD` policies.
