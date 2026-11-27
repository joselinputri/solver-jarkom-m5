# Soal 11 - Casper Jadi Hantu

Tidak ada perangkat lain yang boleh ping Casper, termasuk Balthasar yang satu switch. Casper sendiri tetap boleh ping siapa saja, dan layanan TCP 5000 Casper tetap hidup.

Pakai policy `INPUT DROP` dan `DROP` untuk ICMP masuk (bukan `REJECT`, biar pengirim tidak tahu host-nya ada), tapi pasang `ESTABLISHED,RELATED` supaya balasan ping yang Casper kirim ke luar tetap bisa masuk.

---

`/root/magi-casper-fw.sh`:

```bash
cat > /root/magi-casper-fw.sh <<'EOF'
iptables -P INPUT ACCEPT
iptables -F INPUT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT
iptables -P INPUT DROP
iptables -S
EOF

bash /root/magi-casper-fw.sh
```

Dari Balthasar (`10.64.4.59`) dan Lilith (`10.64.4.74`), `ping -c3 10.64.4.58` harus 0/3. Dari Casper ke Balthasar dan Lilith harus 3/3. `nc` ke port 5000 Casper tetap berhasil.
