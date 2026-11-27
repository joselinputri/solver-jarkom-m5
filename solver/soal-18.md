# Soal 18 - Gerbang Monolith dan Radar (Zona Sensitif Shigeru)

Di Shigeru, `eth0` menghadap Switch-Monolith (`10.64.4.81/29`), `eth2` ke Makoto/Radar (`10.64.4.169/30`), dan **`eth1` yang menghadap Gendo** (`10.64.4.114/30`). Node dalam zona bebas mulai koneksi ke mana saja, node luar tidak boleh masuk kecuali ping dari subnet Terminal (`10.64.4.56/29`).

Tolak pakai `-i eth1` (berdasarkan arah datang), jangan tulis subnet luar satu per satu.

---

`/root/shigeru-fw.sh`:

```bash
cat > /root/shigeru-fw.sh <<'EOF'
iptables -F FORWARD
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth1 -s 10.64.4.56/29 -p icmp --icmp-type echo-request -j ACCEPT
iptables -A FORWARD -i eth1 -j DROP
iptables -S
EOF

wc -l /root/shigeru-fw.sh; dash -n /root/shigeru-fw.sh && echo OK
bash /root/shigeru-fw.sh
bash /root/shigeru-fw.sh
```

Urutan rule harus: `ESTABLISHED,RELATED` → pengecualian ping Terminal (`-p icmp --icmp-type echo-request`) → `-i eth1 -j DROP`.

Cara uji:
```bash
# Reset counter di Shigeru sebelum tiap tes: iptables -Z FORWARD

# 1. Dari Casper (Terminal) ke Zeruel (10.64.4.82) dan Radar-Array (10.64.4.90) -> 3/3
ping -c3 10.64.4.82

# 2. Dari Lilith ke Zeruel & Radar-Array -> 0/5, counter DROP di Shigeru naik ~5 paket
ping -c5 10.64.4.82
ping -c5 10.64.4.90

# 3. Dari Zeruel ke Lilith (10.64.4.74) dan 8.8.8.8 -> 3/3
ping -c3 10.64.4.74
ping -c3 8.8.8.8
```

Untuk uji TCP: jangan tes Casper ke Zeruel kalau DNAT soal 17 masih aktif di Fuyutsuki — pakai Radar-Array (`10.64.4.90`) buat Casper, dan Zeruel (`10.64.4.82`) buat Lilith. Keduanya harus timeout (`exit=1 durasi=3s` dengan `nc -w 3`) dan counter DROP naik.
