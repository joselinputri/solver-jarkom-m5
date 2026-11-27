# Soal 13 - Brankas Balthasar (Port 5000 dan 5001)

Hanya Magi-Casper (`10.64.4.58`) dan semua Pilot (`Unit-01` `.66`, `Unit-02` `.67`, `Unit-00` `.68`, `Sachiel` `3.130`) yang boleh menyambung ke TCP 5000 dan 5001 Balthasar. Node lain termasuk Melchior yang satu switch harus langsung ditolak (`REJECT --reject-with tcp-reset`), bukan timeout. Lalu lintas lain tidak boleh terganggu, dan Balthasar tetap bisa ping `8.8.8.8`.

---

`/root/magi-balthasar-fw.sh`:

```bash
cat > /root/magi-balthasar-fw.sh <<'EOF'
ALLOW="10.64.4.58,10.64.4.66,10.64.4.67,10.64.4.68,10.64.3.130"
iptables -F INPUT
iptables -A INPUT -s $ALLOW -p tcp -m multiport --dports 5000,5001 -j ACCEPT
iptables -A INPUT -p tcp -m multiport --dports 5000,5001 -j REJECT --reject-with tcp-reset
iptables -S
EOF

bash /root/magi-balthasar-fw.sh
```

Tes `nc` ke port 5000 dan 5001:
- Dari Unit-01 → berhasil (`exit=0`)
- Dari Lilith dan Melchior → langsung ditolak (`exit=1 durasi=0s`)
- Balthasar masih bisa `ping -c3 8.8.8.8`
