# Soal 7 - Membangunkan MAGI (Listener Netcat)

Pasang `iptables` dan `netcat-traditional` lewat `/root/magi-<nama>.sh`, lalu nyalakan listener: Casper (5000), Balthasar (5000 dan 5001), Melchior (5000). Netcat bawaan `debinet` itu OpenBSD, jadi `update-alternatives --set nc /bin/nc.traditional` wajib dijalankan.

---

Contoh `/root/magi-casper.sh` (untuk Balthasar ganti `PORTS="5000 5001"`, untuk Melchior sama seperti Casper):

```bash
cat > /root/magi-casper.sh <<'EOF'
PORTS="5000"
echo "nameserver 8.8.8.8" > /etc/resolv.conf
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y iptables netcat-traditional procps
update-alternatives --set nc /bin/nc.traditional
for p in $PORTS; do
  pkill -f "while true; do nc -l -p $p" 2>/dev/null
  pkill -f "nc -l -p $p" 2>/dev/null
  : > /root/magi-$p.log
  nohup bash -c "while true; do nc -l -p $p >> /root/magi-$p.log; done" >/dev/null 2>&1 &
done
sleep 1
ss -ltn
EOF

bash /root/magi-casper.sh
```

Dari Lilith, ping dulu sampai 0% loss biar ARP hangat, lalu kirim pesan tes:

```bash
ping -c3 10.64.4.58; ping -c3 10.64.4.59; ping -c3 10.64.4.60
echo "ke Casper 5000" | nc -w 2 10.64.4.58 5000
echo "ke Balthasar 5000" | nc -w 2 10.64.4.59 5000
echo "ke Balthasar 5001" | nc -w 2 10.64.4.59 5001
echo "ke Melchior 5000" | nc -w 2 10.64.4.60 5000
```

Di tiap MAGI cek `ss -ltn; tail /root/magi-*.log`. Listener hilang kalau node restart, jadi tinggal jalankan ulang scriptnya.
