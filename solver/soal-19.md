# Soal 19 - Hukuman untuk Sang Pengkhianat (Isolasi Armisael)

Semua lalu lintas masuk dan keluar Armisael (`10.64.4.83`) diblokir, termasuk ke gateway (Shigeru `10.64.4.81`) dan tetangga satu switch (Zeruel `10.64.4.82`). Isolasi tidak boleh dikerjakan di dalam Armisael. Zeruel tetap normal.

Kenapa dua node: Zeruel satu switch dengan Armisael, jadi paket antar keduanya tidak lewat Shigeru. Rule di Shigeru saja tidak menutup jalur itu.

---

Shigeru (`/root/shigeru-isolasi.sh`):

```bash
cat > /root/shigeru-isolasi.sh <<'EOF'
A=10.64.4.83
iptables -D INPUT -s $A -j DROP 2>/dev/null
iptables -D OUTPUT -d $A -j DROP 2>/dev/null
iptables -D FORWARD -s $A -j DROP 2>/dev/null
iptables -D FORWARD -d $A -j DROP 2>/dev/null
iptables -I INPUT 1 -s $A -j DROP
iptables -I OUTPUT 1 -d $A -j DROP
iptables -I FORWARD 1 -s $A -j DROP
iptables -I FORWARD 1 -d $A -j DROP
iptables -S
EOF

wc -l /root/shigeru-isolasi.sh; dash -n /root/shigeru-isolasi.sh && echo OK
bash /root/shigeru-isolasi.sh
bash /root/shigeru-isolasi.sh
```

Setelah dua kali jalan, `iptables -S` berisi tepat 7 rule (4 isolasi + 3 dari soal 18). Pakai `-I 1` supaya berada di atas `ESTABLISHED` dan pengecualian Terminal soal 18. Jangan di-flush biar rule soal 18 tetap utuh.

Zeruel (`/root/zeruel-isolasi.sh` — Alpine, pakai `sh` bukan `bash`):

```bash
cat > /root/zeruel-isolasi.sh <<'EOF'
A=10.64.4.83
iptables -D INPUT -s $A -j DROP 2>/dev/null
iptables -D OUTPUT -d $A -j DROP 2>/dev/null
iptables -I INPUT 1 -s $A -j DROP
iptables -I OUTPUT 1 -d $A -j DROP
iptables -S
EOF

wc -l /root/zeruel-isolasi.sh; sh -n /root/zeruel-isolasi.sh && echo OK
sh /root/zeruel-isolasi.sh
sh /root/zeruel-isolasi.sh
```

Setelah dua kali jalan tepat 2 rule (`INPUT` dan `OUTPUT`).

Persiapan listener port 9000 di Armisael, Zeruel, dan Lilith (matikan listener lama di Zeruel dulu dengan `killall -9 nc`):
```bash
nc -l 9000 > /root/tes-19.log &
ss -ltn
```

Uji (`iptables -Z` di Shigeru dan Zeruel sebelum tiap tes):
- Dari Armisael: `ping -c3` ke `10.64.4.81`, `10.64.4.82`, `8.8.8.8`, `10.64.4.74` semuanya `0/3`. `nc` ke `8.8.8.8 53`, `10.64.4.82 9000`, `10.64.4.74 9000` gagal semua.
- Dari Zeruel: `ping -c3 8.8.8.8` dan `10.64.4.74` `3/3`, `nc` ke `10.64.4.74 9000` dan `8.8.8.8 53` berhasil.
