# Soal 15 - Banjir Ping di Pusat Komando (Tokyo3-Core)

Batasi Tokyo3-Core (`10.64.4.106`) supaya cuma jawab maksimal 5 ping per detik yang masuk, kelebihannya di-DROP. Ping yang dikirim Tokyo3-Core sendiri tidak boleh dibatasi.

---

`/root/tokyo3-fw.sh`:

```bash
cat > /root/tokyo3-fw.sh <<'EOF'
iptables -F INPUT
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/second --limit-burst 5 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
iptables -S
EOF

wc -l /root/tokyo3-fw.sh; dash -n /root/tokyo3-fw.sh && echo OK
bash /root/tokyo3-fw.sh
bash /root/tokyo3-fw.sh
```

Setelah dua kali jalan, tetap tepat 2 rule (`--limit-burst 5` nilai bawaan jadi tidak tampil di `iptables -S`). Rule hanya mencocokkan `echo-request` di `INPUT`, jadi `echo-reply` (balasan saat Tokyo3-Core ping keluar) tidak ikut kena limit.

Cara uji:
```bash
# 1. Ping pelan (di Tokyo3-Core: iptables -Z INPUT dulu)
# Dari Lilith:
ping -c3 10.64.4.106
ping -i 3 -c5 10.64.4.106
# Counter DROP di Tokyo3-Core harus tetap 0

# 2. Ping rapat (reset counter dulu, lalu dari Lilith pakai -i 0.1)
ping -i 0.1 -c50 10.64.4.106
# Pakai -i 0.1 lebih jelas daripada -i 0.2 — ACCEPT sekitar 30, DROP sekitar 20

# 3. Ping keluar dari Tokyo3-Core sendiri
ping -i 0.1 -c50 8.8.8.8 | tail -3
# 50/50 masuk, counter INPUT ACCEPT dan DROP tetap 0
```

Pastikan juga TCP 80 dan 8080 dari Lilith tetap `exit=0`.
