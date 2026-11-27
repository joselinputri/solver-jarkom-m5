# Soal 16 - Pencuri yang Mencoba Setiap Pintu (Dummy-Plug)

Koneksi TCP dari Dummy-Plug (`10.64.4.51`) ke port 22, 23, dan 3306 di Tokyo3-Core (`10.64.4.106`) dicatat di log dengan prefix `SCAN-NERV: `, lalu ditolak seketika (`REJECT --reject-with tcp-reset`). Rule soal 15 tidak boleh hilang. Port 80, 8080, dan klien lain tidak boleh terganggu.

---

`/root/tokyo3-scan.sh` (tidak me-flush `INPUT` supaya rule soal 15 tetap utuh; pakai `-D` dulu baru `-A`):

```bash
cat > /root/tokyo3-scan.sh <<'EOF'
iptables -D INPUT -s 10.64.4.51 -p tcp -m multiport --dports 22,23,3306 -j LOG --log-prefix "SCAN-NERV: " 2>/dev/null
iptables -D INPUT -s 10.64.4.51 -p tcp -m multiport --dports 22,23,3306 -j REJECT --reject-with tcp-reset 2>/dev/null
iptables -A INPUT -s 10.64.4.51 -p tcp -m multiport --dports 22,23,3306 -j LOG --log-prefix "SCAN-NERV: "
iptables -A INPUT -s 10.64.4.51 -p tcp -m multiport --dports 22,23,3306 -j REJECT --reject-with tcp-reset
iptables -S
EOF

wc -l /root/tokyo3-scan.sh; dash -n /root/tokyo3-scan.sh && echo OK
bash /root/tokyo3-scan.sh
bash /root/tokyo3-scan.sh
```

`LOG` harus di atas `REJECT`, kalau kebalik counter `LOG` tetap 0.

Cara uji supaya terbukti penolakan dari rule (bukan karena port-nya memang tutup):
```bash
# Di Tokyo3-Core: nyalakan listener sementara di 22, 23, 3306
iptables -Z INPUT
for p in 22 23 3306; do nc -l -p $p > /dev/null & done
ss -ltn

# Dari Dummy-Plug: tes port sensitif
for p in 22 23 3306; do
  s=$(date +%s); echo | nc -w 2 10.64.4.106 $p; echo "port $p exit=$? durasi=$(( $(date +%s) - s ))s"
done
# Ketiganya harus exit=1 durasi=0s

# Di Tokyo3-Core: cek counter LOG dan REJECT masing-masing 3 paket (180 byte)
iptables -L INPUT -n -v
dmesg | grep SCAN-NERV | tail -5

# Bersihkan listener sementara
pkill -f 'nc -l -p (22|23|3306)'
```

Dari Dummy-Plug ke port 80 dan 8080 harus tetap `exit=0`. Dari Entry-Plug ke port 22/23/3306 saat listener hidup juga `exit=0` dan tidak menaikkan counter.
