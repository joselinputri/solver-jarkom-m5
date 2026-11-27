# Soal 9 - Jalur Belakang Diutak-Atik (`break_routing.sh` di Shigeru)

Lilith tidak bisa ping Armisael, padahal Armisael masih bisa ping gateway-nya sendiri (Shigeru).

---

## `break_routing.sh`

Ada 4 masalah yang ditanam script sabotase di Shigeru:
1. `ip_forward` dimatikan (`0`)
2. Default route Shigeru diarahkan ke Makoto (`.170`), membentuk routing loop
3. Route `blackhole` ke subnet Dogma (`10.64.4.72/29`, tempat Lilith)
4. `ip rule` (`iif eth0 lookup 100`) yang membuang paket forward dari Monolith ke tabel 100 berisi `unreachable default`

Kenapa Armisael tetap bisa ping gateway: karena paket ke Shigeru sendiri tidak lewat proses forwarding dan tidak kena `iif`.

---

## (di Shigeru)

Menjalankan ulang `shigeru-ip.sh` dan `shigeru.sh` saja **tidak cukup**, karena `blackhole` dan `ip rule` tidak ikut terhapus. Jalankan perbaikan ini:

```bash
P=10.64
echo 1 > /proc/sys/net/ipv4/ip_forward
ip route replace default via $P.4.113
ip route del blackhole $P.4.72/29 2>/dev/null
ip rule del iif eth0 lookup 100 priority 90 2>/dev/null
ip route flush table 100 2>/dev/null

cat /proc/sys/net/ipv4/ip_forward; ip route; ip rule
```

Setelah langkah terakhir, ping dari Lilith ke Armisael (`ping -c3 10.64.4.83`) kembali 0% loss.
