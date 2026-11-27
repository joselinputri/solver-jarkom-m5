# Soal 17 - Sihir Hitam di Jalur Paket (DNAT di Fuyutsuki)

Di Fuyutsuki, alihkan setiap koneksi TCP dari Magi-Casper (`10.64.4.58`) ke Zeruel (`10.64.4.82`) supaya sampai di Pen-Pen (`10.64.3.194`). Balasan ke Casper harus tetap terlihat datang dari Zeruel. Ping tidak dialihkan, klien lain tidak terkena.

---

`/root/fuyutsuki-dnat.sh`:

```bash
cat > /root/fuyutsuki-dnat.sh <<'EOF'
iptables -t nat -D PREROUTING -s 10.64.4.58 -d 10.64.4.82 -p tcp -j DNAT --to-destination 10.64.3.194 2>/dev/null
iptables -t nat -A PREROUTING -s 10.64.4.58 -d 10.64.4.82 -p tcp -j DNAT --to-destination 10.64.3.194
iptables -t nat -S
EOF

wc -l /root/fuyutsuki-dnat.sh; dash -n /root/fuyutsuki-dnat.sh && echo OK
bash /root/fuyutsuki-dnat.sh
bash /root/fuyutsuki-dnat.sh
```

Tidak perlu `SNAT`/`MASQUERADE` tambahan karena balasan Pen-Pen balik lewat Fuyutsuki dan `conntrack` otomatis menulis ulang sumbernya jadi `.82`.

Install `conntrack` di Fuyutsuki buat ambil tabel (`apt-get install -y conntrack`; kalau repo error tanggal boleh tambah `-o Acquire::Check-Date=false`). `/proc/net/nf_conntrack` tidak ada di container, jadi bukti pakai `conntrack -L`.

Siapkan listener port 9000 (ingat sintaks `nc` Zeruel dan Pen-Pen beda):
```bash
# Di Zeruel (Alpine busybox: tanpa -p)
nc -l 9000 > /root/zeruel-9000.log &

# Di Pen-Pen (netcat-traditional: pakai -p)
nc -l -p 9000 > /root/penpen-9000.log &
```

Uji dari Magi-Casper dan cek di Fuyutsuki:
```bash
# Di Magi-Casper
echo "pesan soal 17 dari Casper" | nc -w 2 10.64.4.82 9000; echo "exit=$?"
# Harus exit=0, isi muncul di /root/penpen-9000.log, /root/zeruel-9000.log kosong

# Segera ambil tabel conntrack di Fuyutsuki (entri TCP selesai bertahan ~2 menit)
conntrack -L -p tcp 2>&1 | grep 9000
iptables -t nat -L PREROUTING -n -v

# Ping dari Casper ke Zeruel tetap 3/3 dan counter DNAT tidak naik
ping -c3 10.64.4.82
```

Kontrol dari Lilith ke `10.64.4.82 9000` (nyalakan ulang listener Zeruel dulu) harus tetap sampai ke Zeruel, bukan ke Pen-Pen.
