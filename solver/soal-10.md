# Soal 10 - Para Pilot Terkunci di Dalam (`break_nat.sh` di Misato dan Gendo)

Unit-01, Unit-02, dan Unit-00 di Cage tidak bisa ping `8.8.8.8`, padahal Spy di Intel aman-aman saja dan ping dari Cage ke Lilith normal. Script `break_nat.sh` dijalankan di Misato dan di Gendo.

---

## `break_nat.sh`

Dua masalah sekaligus, satu di tiap router:
- **Di Misato**: traffic Cage (`10.64.4.64/29`) ke luar prefix internal (`! -d $P.0.0/16`) di-SNAT ke IP palsu `172.31.99.1` — alamat yang tidak ikut di-masquerade dan dibuang firewall Gendo.
- **Di Gendo**: ada rule `RETURN` di posisi 1 `POSTROUTING` untuk subnet Cage, jadi paket Cage tidak pernah kena `MASQUERADE`.

Memperbaiki salah satu router saja belum cukup.

Kenapa Cage terdampak tapi Spy tidak: kedua rule cuma mencocokkan subnet Cage (`10.64.4.64/29`). Spy ada di `10.64.4.100/30` jadi tidak kena. Cage ke Lilith normal karena tujuannya internal (tidak cocok `! -d 10.64.0.0/16` di Misato dan tidak lewat `POSTROUTING eth0` Gendo).

Alamat sumber yang benar diterjemahkan hanya di **Gendo** (lewat `MASQUERADE`).

---

## perbaikan

```bash
# Di Misato
iptables -t nat -F POSTROUTING

# Di Gendo
bash /root/gendo.sh
```

Cek `iptables -t nat -S` di Gendo, `iptables -t nat -L POSTROUTING -n -v` di Misato, lalu dari Unit-01: `ping -c3 8.8.8.8`.
