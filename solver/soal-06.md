# Soal 6 - IP Statis Node Non-Router (Persisten)

Semua 25 node non-router dikasih IP statis dan gateway. Bikin `/root/<nama>-ip.sh` buat langsung jalan, dan tulis `/etc/network/interfaces` supaya bertahan setelah restart.

---

Contoh di Unit-01 (ganti `IF`, `IP`, `netmask`, dan `gateway` sesuai tabel di bawah):

```bash
cat > /root/unit-01-ip.sh <<'EOF'
ip addr flush dev eth0
ip addr add 10.64.4.66/29 dev eth0
ip link set eth0 up
ip route replace default via 10.64.4.65
EOF
bash /root/unit-01-ip.sh

cat > /etc/network/interfaces <<'EOF'
auto eth0
iface eth0 inet static
  address 10.64.4.66
  netmask 255.255.255.248
  gateway 10.64.4.65
EOF

ip -br a; ping -c2 10.64.4.65
```

Tabel IP semua 25 node (prefix `10.64`):

| Node | IF | IP | Gateway |
|------|----|----|---------|
| Quarters | eth0 | 10.64.0.2/23 | 10.64.0.1 |
| Comm-Net | eth0 | 10.64.2.2/24 | 10.64.2.1 |
| Hangar-Crew | eth0 | 10.64.3.2/25 | 10.64.3.1 |
| Sachiel | eth0 | 10.64.3.130/26 | 10.64.3.129 |
| Pen-Pen | eth1 | 10.64.3.194/27 | 10.64.3.193 |
| Medic-Bay | eth1 | 10.64.3.195/27 | 10.64.3.193 |
| Relay-Node | eth0 | 10.64.3.226/27 | 10.64.3.225 |
| Garden-Staff | eth0 | 10.64.4.2/27 | 10.64.4.1 |
| Dock-Crew | eth0 | 10.64.4.34/28 | 10.64.4.33 |
| Entry-Plug | eth0 | 10.64.4.50/29 | 10.64.4.49 |
| Dummy-Plug | eth0 | 10.64.4.51/29 | 10.64.4.49 |
| Magi-Casper | eth0 | 10.64.4.58/29 | 10.64.4.57 |
| Magi-Balthasar | eth1 | 10.64.4.59/29 | 10.64.4.57 |
| Magi-Melchior | eth0 | 10.64.4.60/29 | 10.64.4.57 |
| Unit-01 | eth0 | 10.64.4.66/29 | 10.64.4.65 |
| Unit-02 | eth0 | 10.64.4.67/29 | 10.64.4.65 |
| Unit-00 | eth0 | 10.64.4.68/29 | 10.64.4.65 |
| Lilith | eth1 | 10.64.4.74/29 | 10.64.4.73 |
| Adam | eth1 | 10.64.4.75/29 | 10.64.4.73 |
| Zeruel | eth0 | 10.64.4.82/29 | 10.64.4.81 |
| Armisael | eth0 | 10.64.4.83/29 | 10.64.4.81 |
| Radar-Array | eth0 | 10.64.4.90/29 | 10.64.4.89 |
| Archive-Vault | eth0 | 10.64.4.98/30 | 10.64.4.97 |
| Spy | eth0 | 10.64.4.102/30 | 10.64.4.101 |
| Tokyo3-Core | eth0 | 10.64.4.106/30 | 10.64.4.105 |

Netmask: `/23 = 255.255.254.0`, `/24 = 255.255.255.0`, `/25 = 255.255.255.128`, `/26 = 255.255.255.192`, `/27 = 255.255.255.224`, `/28 = 255.255.255.240`, `/29 = 255.255.255.248`, `/30 = 255.255.255.252`.

Hati-hati jangan salah tempel antar MAGI (`Balthasar` pakai `eth1`, `Casper` & `Melchior` pakai `eth0`). Setelah pasang di Unit-01, stop lalu start node Unit-01 di GNS3 dan cek `ip -br a` + `ip route` tanpa menjalankan script apa pun.
