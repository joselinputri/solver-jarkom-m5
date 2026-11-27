# Soal 4 - NAT dan Akses Internet

Kasih akses internet ke seluruh jaringan lewat Gendo. Pakai `MASQUERADE` (bukan `SNAT --to-source`) biar tidak perlu diubah kalau IP NAT1 ganti. `-s $P.0.0/16` membatasi hanya prefix internal, `-o eth0` membatasi hanya traffic yang keluar ke NAT1 — jadi traffic antar-LAN tidak ikut di-NAT dan tetap bawa alamat asli.

---

`/root/gendo.sh` (menimpa versi soal 3; `POSTROUTING` di-flush dulu biar aman kalau dijalankan ulang):

```bash
cat > /root/gendo.sh <<'EOF'
P=10.64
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
iptables -t nat -A POSTROUTING -s $P.0.0/16 -o eth0 -j MASQUERADE
EOF

bash /root/gendo.sh
bash /root/gendo.sh
iptables -t nat -S
```

Di Armisael dan Lilith (serta node lain yang nanti install paket), pasang DNS dulu:
```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

Bukti:
```bash
# Di Armisael dan Lilith
ping -c3 8.8.8.8
ping -c3 deb.debian.org

# Di Gendo
iptables -t nat -L POSTROUTING -n -v
```

Counter NAT hanya menghitung paket pertama tiap koneksi (sisanya lewat conntrack), jadi angkanya memang kecil — itu wajar, bukan paket hilang.
