# Soal 20 - Uji Kebakaran Geofront (Save/Restore Idempoten)

Pilih tiga node sendiri, minimal satu router (contoh yang bagus: **Gendo**, **Shigeru**, **Magi-Casper**). Simpan rule dengan `iptables-save > /root/<nama>.rules`, hapus semua rule (filter + nat) dan rute buatan sendiri, lalu pulihkan dengan `iptables-restore` dan `/root/<nama>.sh` **dua kali berturut-turut**. Jumlah baris `iptables -S`, `iptables -t nat -S`, dan `ip route` harus sama persis sebelum hapus, pulih 1, dan pulih 2.

---

## Alur Tiap Node

**1. Simpan dan catat jumlah baris awal:**
```bash
iptables-save > /root/<nama>.rules
iptables -S | wc -l; iptables -t nat -S | wc -l; ip route | wc -l
```

**2. Hapus semua rule dan rute buatan sendiri:**
```bash
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F && iptables -X
iptables -t nat -F && iptables -t nat -X

# Hapus rute buatan sendiri satu per satu (JANGAN ip route flush, nanti default route DHCP Gendo hilang)
ip route del <network>/<prefix> via <gateway>
```

**3. Pulihkan dua kali berturut-turut:**
```bash
iptables-restore < /root/<nama>.rules
bash /root/<nama>.sh
iptables -S | wc -l; iptables -t nat -S | wc -l; ip route | wc -l

# Ulangi sekali lagi untuk bukti idempoten (angka harus sama persis)
iptables-restore < /root/<nama>.rules
bash /root/<nama>.sh
iptables -S | wc -l; iptables -t nat -S | wc -l; ip route | wc -l
```

Angka yang diharapkan pada kondisi di atas:
- **Gendo**: filter `10`, nat `5`, rute `31` → setelah hapus: `3`, `4`, `10` → pulih 1 & 2: `10`, `5`, `31`
- **Shigeru**: filter `10`, nat `4`, rute `5` → setelah hapus: `3`, `4`, `3` → pulih 1 & 2: `10`, `4`, `5`
- **Magi-Casper**: filter `7`, nat `4`, rute `2` → setelah hapus: `3`, `4`, `1` → pulih 1 & 2: `7`, `4`, `2`

---

## Yang Sering Salah

- Hanya `iptables -F` tanpa reset policy ke `ACCEPT` → policy `DROP` tetap nyangkut
- Lupa hapus tabel `nat` (`-t nat -F`)
- Pakai `ip route flush` → default route DHCP dan rute connected ikut hilang
- Script rute pakai `ip route add` bukan `ip route replace` → gagal `File exists` di pemulihan kedua
- Pemulihan cuma dijalankan sekali atau tidak membuktikan node berfungsi lagi (ping / `nc` setelah pulih)
