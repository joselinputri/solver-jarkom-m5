# Soal 3 - Routing Statis

Router selain Gendo cukup punya satu default route ke atas ditambah rute ke subnet di bawahnya. Gendo pakai summarization untuk 4 pasang link/subnet:
- `4.160/30` + `4.164/30` → `4.160/29` (Fuyutsuki)
- `4.80/29` + `4.88/29` → `4.80/28` (Shigeru)
- `4.136/30` + `4.140/30` → `4.136/29` (Yui)
- `4.152/30` + `4.156/30` → `4.152/29` (Asuka)

---

`/root/gendo.sh` (versi soal 3 — nanti ditimpa di soal 4 dan 5):

```bash
cat > /root/gendo.sh <<'EOF'
P=10.64
echo 1 > /proc/sys/net/ipv4/ip_forward
r(){ ip route replace $P.$1 via $P.$2; }
ip route show default | grep -q . || echo "WARNING: default route dari DHCP belum ada"
r 4.160/29 4.110; r 4.56/29 4.110; r 4.72/29 4.110; r 3.192/27 4.110
r 4.80/28 4.114; r 4.168/30 4.114
r 4.64/29 4.118
r 4.100/30 4.122
r 0.0/23 4.126; r 3.0/25 4.126; r 4.0/27 4.126; r 4.32/28 4.126; r 4.136/29 4.126; r 4.144/30 4.126
r 2.0/24 4.130; r 4.148/30 4.130; r 3.224/27 4.130
r 4.96/30 4.134; r 4.152/29 4.134; r 3.128/26 4.134; r 4.48/29 4.134
EOF

bash /root/gendo.sh; ip route
```

Router lain (`/root/<nama>.sh`, pakai header `P=10.64` dan `r(){ ip route replace $P.$1 via $P.$2; }`):

| Router | Isi |
|--------|-----|
| Fuyutsuki | `ip route replace default via $P.4.109; r 3.192/27 4.162; r 4.72/29 4.166` |
| Shigeru | `ip route replace default via $P.4.113; r 4.88/29 4.170` |
| Yui | `ip route replace default via $P.4.125; r 4.0/27 4.138; r 0.0/23 4.142; r 4.32/28 4.146` |
| Hikari | `ip route replace default via $P.4.129; r 3.224/27 4.150` |
| Asuka | `ip route replace default via $P.4.133; r 3.128/26 4.154; r 4.48/29 4.158` |
| Misato | `ip route replace default via 10.64.4.117` |
| Kaji | `ip route replace default via 10.64.4.121` |
| Shinji | `ip route replace default via 10.64.4.137` |
| Rei | `ip route replace default via 10.64.4.141` |
| Mari | `ip route replace default via 10.64.4.145` |
| Kaworu | `ip route replace default via 10.64.4.149` |
| Kensuke | `ip route replace default via 10.64.4.153` |
| Ritsuko | `ip route replace default via 10.64.4.157` |
| Maya | `ip route replace default via 10.64.4.161` |
| Toji | `ip route replace default via 10.64.4.165` |
| Makoto | `ip route replace default via 10.64.4.169` |

IP sementara buat node uji (nanti dipersistenkan di soal 6 — **hati-hati Lilith pakai `eth1`**):
```bash
# Armisael
ip addr add 10.64.4.83/29 dev eth0; ip link set eth0 up; ip route replace default via 10.64.4.81
# Lilith (eth1!)
ip addr add 10.64.4.74/29 dev eth1; ip link set eth1 up; ip route replace default via 10.64.4.73
# Sachiel
ip addr add 10.64.3.130/26 dev eth0; ip link set eth0 up; ip route replace default via 10.64.3.129
# Comm-Net
ip addr add 10.64.2.2/24 dev eth0; ip link set eth0 up; ip route replace default via 10.64.2.1
```

Dari Armisael, ping ke ketiganya harus 0% loss:
```bash
ping -c2 10.64.4.74; ping -c2 10.64.3.130; ping -c2 10.64.2.2
```
