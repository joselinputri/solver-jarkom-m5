# Soal 2 - Setup IP Router dan IP Forwarding

Semua 17 router dikasih IP per interface dan `ip_forward=1`. Hanya Gendo yang DHCP di `eth0` (ke NAT1). Di image `debinet`, klien DHCP-nya ada di `/gns3/bin/udhcpc` (tidak ada di `PATH`, `dhclient`/`dhcpcd` juga tidak ada).

---

`/root/gendo-ip.sh`:

```bash
cat > /root/gendo-ip.sh <<'EOF'
P=10.64
echo 1 > /proc/sys/net/ipv4/ip_forward
s(){ ip addr flush dev $1; ip addr add $2 dev $1; ip link set $1 up; }
ip link set eth0 up
if ! ip route show default | grep -q .; then
  /gns3/bin/udhcpc -i eth0 -n -q -t 3 || {
    echo "DHCP gagal, fallback statis"
    ip addr add 192.168.122.100/24 dev eth0
    ip route replace default via 192.168.122.1
  }
fi
s eth1 $P.4.105/30
s eth2 $P.4.109/30
s eth3 $P.4.113/30
s eth4 $P.4.117/30
s eth5 $P.4.121/30
s eth6 $P.4.125/30
s eth7 $P.4.129/30
s eth8 $P.4.133/30
EOF

bash /root/gendo-ip.sh; ip -br a
```

Router lain pakai template yang sama, tinggal ganti baris `s`:

```bash
cat > /root/<nama>-ip.sh <<'EOF'
P=10.64
echo 1 > /proc/sys/net/ipv4/ip_forward
s(){ ip addr flush dev $1; ip addr add $2 dev $1; ip link set $1 up; }
<baris s dari tabel di bawah>
EOF

bash /root/<nama>-ip.sh; ip -br a
```

| Router | Baris `s` |
|--------|-----------|
| Fuyutsuki | `s eth0 $P.4.110/30; s eth1 $P.4.57/29; s eth2 $P.4.161/30; s eth3 $P.4.165/30` |
| Shigeru | `s eth1 $P.4.114/30; s eth0 $P.4.81/29; s eth2 $P.4.169/30` |
| Misato | `s eth1 $P.4.118/30; s eth0 $P.4.65/29` |
| Kaji | `s eth0 $P.4.122/30; s eth1 $P.4.101/30` |
| Yui | `s eth0 $P.4.126/30; s eth1 $P.4.137/30; s eth2 $P.4.141/30; s eth3 $P.4.145/30; s eth4 $P.3.1/25` |
| Hikari | `s eth0 $P.4.130/30; s eth1 $P.4.149/30; s eth2 $P.2.1/24` |
| Asuka | `s eth0 $P.4.134/30; s eth1 $P.4.153/30; s eth2 $P.4.157/30; s eth3 $P.4.97/30` |
| Shinji | `s eth0 $P.4.138/30; s eth1 $P.4.1/27` |
| Rei | `s eth0 $P.4.142/30; s eth1 $P.0.1/23` |
| Mari | `s eth0 $P.4.146/30; s eth1 $P.4.33/28` |
| Kaworu | `s eth0 $P.4.150/30; s eth1 $P.3.225/27` |
| Kensuke | `s eth0 $P.4.154/30; s eth1 $P.3.129/26` |
| Ritsuko | `s eth0 $P.4.158/30; s eth1 $P.4.49/29` |
| Maya | `s eth2 $P.4.162/30; s eth0 $P.3.193/27` |
| Toji | `s eth0 $P.4.166/30; s eth1 $P.4.73/29` |
| Makoto | `s eth0 $P.4.170/30; s eth1 $P.4.89/29` |

Cek ping antar link (parent ke child):
```bash
# Gendo
for i in 110 114 118 122 126 130 134; do ping -c1 -W1 10.64.4.$i; done
# Yui
for i in 138 142 146; do ping -c1 -W1 10.64.4.$i; done
# Hikari: 10.64.4.150 | Asuka: 154 158 | Fuyutsuki: 162 166 | Shigeru: 170
```

Kalau node GNS3 di-restart, IP, rute, dan `ip_forward` hilang — tinggal jalankan ulang `bash /root/<nama>-ip.sh` lalu `bash /root/<nama>.sh`.
