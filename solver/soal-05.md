# Soal 5 - Firewall Gendo (Policy DROP)

Ubah policy `INPUT` dan `FORWARD` di Gendo jadi `DROP`, lalu izinkan loopback, DHCP dari NAT1 (`sport 67 dport 68`), balasan koneksi, internal ke internet, antar-LAN, dan internal ke Gendo sendiri. Semua ditulis di `/root/gendo.sh` versi final.

---

`/root/gendo.sh` (versi final — rute + NAT + firewall):

```bash
cat > /root/gendo.sh <<'EOF'
P=10.64
WAN=eth0
echo 1 > /proc/sys/net/ipv4/ip_forward
r(){ ip route replace $P.$1 via $P.$2; }
ip route show default | grep -q . || echo "WARNING: default route ke NAT1 belum ada"
r 4.160/29 4.110; r 4.56/29 4.110; r 4.72/29 4.110; r 3.192/27 4.110
r 4.80/28 4.114; r 4.168/30 4.114
r 4.64/29 4.118
r 4.100/30 4.122
r 0.0/23 4.126; r 3.0/25 4.126; r 4.0/27 4.126; r 4.32/28 4.126; r 4.136/29 4.126; r 4.144/30 4.126
r 2.0/24 4.130; r 4.148/30 4.130; r 3.224/27 4.130
r 4.96/30 4.134; r 4.152/29 4.134; r 3.128/26 4.134; r 4.48/29 4.134
# --- Soal 4: NAT ---
iptables -t nat -F POSTROUTING
iptables -t nat -A POSTROUTING -s $P.0.0/16 -o $WAN -j MASQUERADE
# --- Soal 5: firewall ---
iptables -F INPUT
iptables -F FORWARD
# INPUT: loopback, balasan koneksi, DHCP dari NAT1, internal -> Gendo
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i $WAN -p udp --sport 67 --dport 68 -j ACCEPT
iptables -A INPUT ! -i $WAN -s $P.0.0/16 -j ACCEPT
# FORWARD: (a) balasan, (b) internal -> internet, (c) antar-LAN
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -s $P.0.0/16 -o $WAN -j ACCEPT
iptables -A FORWARD -s $P.0.0/16 -d $P.0.0/16 -j ACCEPT
iptables -P INPUT DROP
iptables -P FORWARD DROP
EOF

bash /root/gendo.sh
bash /root/gendo.sh
iptables -S
```

Setelah dijalankan dua kali, tidak ada rule dobel. Angka `policy DROP` di `INPUT` naik sendiri itu wajar karena ada noise dari jaringan NAT di `eth0`.

Cek dari Armisael:
```bash
ping -c3 8.8.8.8
ping -c3 10.64.4.113   # ke Gendo sendiri
ping -c3 10.64.4.74    # ke Lilith (antar-LAN)
```

Di Gendo cek `iptables -S`, `iptables -L FORWARD -n -v`, dan `ping -c2 8.8.8.8` (OUTPUT tetap ACCEPT).
