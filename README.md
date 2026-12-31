# Wiregurd

sudo apt updates
sudo apt install wireguard

#both
(umask 077 && printf "[Interface]\nPrivateKey= " | sudo tee /etc/wireguard/wg0.conf > /dev/null)
wg genkey | sudo tee -a /etc/wireguard/wg0.conf | wg pubkey | sudo tee /etc/wireguard/publickey

for get the public key and create wg0.conf (ifu need you can change name of config)

idit the connect of congfig files.
/etc/wireguard/wg0.conf

in the server:
[Interface]
PrivateKey = <private key should be here>
ListenPort = 55107
Address = 192.168.4.1
[Peer]
PublicKey = <paste the public key from your home server here>
AllowedIPs = 192.168.4.2/32


in the home Server:
[Interface]
PrivateKey = <private key should be here>
Address = 192.168.4.2
[Peer]
PublicKey = <paste the public key from your VPS here>
AllowedIPs = 192.168.4.1/32
Endpoint = <paste the public ipv4 address of your VPS here>:55107
PersistentKeepalive = 25

sysctl setup :: ip table change in VPS NOT ON THE HOME SERVER

/etc/sysctl.conf

#VPS
net.ipv4.ip_forward=1

#if you wish to IP forward via IPv6 then remove the # from:
net.ipv6.conf.all.forwarding=1

#VPS
sudo sysctl -p
sudo sysctl --system

start tunneling 
sudo systemctl start wg-quick@wg0
sudo systemctl enable wg-quick@wg0


test the connection

ping 192.168.4.2
ping 192.168.4.1



------------------------------------------------------------------------------------------------------------------------

IPTables Setup
On our VPS, we’re going to set up some IPtables rules to forward to a reverse proxy running on our home server.

Replace eth0 with the public interface of your VPS (found using ip a)

# VPS

# By default drop traffic
sudo iptables -P FORWARD DROP

# Allow traffic on specified ports
sudo iptables -A FORWARD -i eth0 -o wg0 -p tcp --syn --dport 80 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o wg0 -p tcp --syn --dport 443 -m conntrack --ctstate NEW -j ACCEPT

# Allow traffic between wg0 and eth0
sudo iptables -A FORWARD -i wg0 -o eth0 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -i wg0 -o eth0 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Forward traffic from eth0 to wg0 on specified ports
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j DNAT --to-destination 192.168.4.2
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j DNAT --to-destination 192.168.4.2

# Forward traffic back to eth0 from wg0 on specified ports
sudo iptables -t nat -A POSTROUTING -o wg0 -p tcp --dport 80 -d 192.168.4.2 -j SNAT --to-source 192.168.4.1
sudo iptables -t nat -A POSTROUTING -o wg0 -p tcp --dport 443 -d 192.168.4.2 -j SNAT --to-source 192.168.4.1
Persisting IPTables
To have these rules persist through reboots, we’ll need to install netfilter-persistent, use it to save the current configuration, and then enable it.

# VPS
sudo apt install netfilter-persistent
sudo netfilter-persistent save
sudo systemctl enable netfilter-persistent
Then we’ll need to use iptables persistent and configure that.

# VPS
sudo apt install iptables-persistent
# hit yes to save the current rules.

-----------------------------------------------------------------------------------------------------------------------------------



any ip like this 

# Forward UDP 45994 (Game port)
sudo iptables -t nat -A PREROUTING -p udp --dport 45994 -j DNAT --to-destination 192.168.4.2:45994
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 45994 -j ACCEPT

# Forward UDP 27015 (Query port)
sudo iptables -t nat -A PREROUTING -p udp --dport 27015 -j DNAT --to-destination 192.168.4.2:27015
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 27015 -j ACCEPT

# Forward UDP 27020 (RCON port)
sudo iptables -t nat -A PREROUTING -p udp --dport 27020 -j DNAT --to-destination 192.168.4.2:27020
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 27020 -j ACCEPT

sudo iptables -t nat -A PREROUTING -p udp --dport 7777 -j DNAT --to-destination 192.168.4.2:7777
sudo iptables -A FORWARD -p udp -d 192.168.4.2 --dport 7777 -j ACCEPT

# Enable NAT (masquerading) for outgoing traffic
sudo iptables -t nat -A POSTROUTING -j MASQUERADE



WARNING REMMEMBER TO PF TO WIREGURD IP OR WIREGUARD IP TO LOCAL IP 
