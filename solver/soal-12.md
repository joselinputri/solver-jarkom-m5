# Soal 12 - Teknisi yang Kelewat Semangat (`break_fw.sh` di Magi-Casper)

Setelah `break_fw.sh` dijalankan di Magi-Casper, Casper tidak bisa ping `8.8.8.8`, tidak bisa `apt-get update`, dan Unit-00 tidak bisa konek ke TCP 5000. Ping ke Casper tetap ditolak (itu memang benar).

---

## Yang Ditanam `break_fw.sh`

Ada 4 penyebab yang ditanam script sabotase:
1. Tidak ada rule `ESTABLISHED,RELATED`, jadi semua balasan koneksi keluar Casper dibuang
2. `-p icmp -j DROP` di urutan atas ikut membuang `echo-reply` untuk ping Casper sendiri — jadi nambah `ESTABLISHED` saja tidak cukup kalau ditaruh di bawahnya
3. TCP 5000 tidak diizinkan
4. `OUTPUT -p udp --dport 53 -j DROP`, jadi DNS gagal dan `apt-get update` tetap gagal walau ping `8.8.8.8` sudah normal

---

## Perbaikan (di Magi-Casper)

```bash
iptables -D OUTPUT -p udp --dport 53 -j DROP
iptables -D INPUT -p icmp -j DROP
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT
iptables -S
```

Policy `INPUT` tetap `DROP`, ping masuk ke Casper tetap ditolak, ping keluar dan balasannya jalan, `apt-get update` di Casper berhasil, dan `nc` dari Unit-00 ke `10.64.4.58 5000` berhasil.
