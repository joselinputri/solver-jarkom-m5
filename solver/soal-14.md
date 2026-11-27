# Soal 14 - Jam Kunjungan Sang Pinguin (Pen-Pen)

Pen-Pen (`10.64.3.194`) hanya boleh dihubungi (ping dan TCP 80) sesuai jadwal:
- Pilot (`10.64.4.66, 10.64.4.67, 10.64.4.68, 10.64.3.130`): 08.00–16.00 WIB Senin–Jumat → **01:00–09:00 UTC**
- Staf Geofront (`10.64.4.74, 10.64.4.75`): 17.00–23.00 WIB setiap hari → **10:00–16:00 UTC**
- Terduga Dummy System (`10.64.4.50, 10.64.4.51, 10.64.4.102`): selalu ditolak tanpa `-m time`
- Lainnya: bebas

Jam node tidak boleh diubah. iptables baca jam UTC (7 jam lebih lambat dari WIB).

---

`/root/pen-pen-fw.sh`:

```bash
cat > /root/pen-pen-fw.sh <<'EOF'
PILOT_START="01:00"
PILOT_STOP="09:00"
PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"
STAF_START="10:00"
STAF_STOP="16:00"
PILOT="10.64.4.66,10.64.4.67,10.64.4.68,10.64.3.130"
STAF="10.64.4.74,10.64.4.75"
DUMMY="10.64.4.50,10.64.4.51,10.64.4.102"
iptables -F INPUT
iptables -A INPUT -s $DUMMY -p icmp --icmp-type echo-request -j DROP
iptables -A INPUT -s $DUMMY -p tcp --dport 80 -j REJECT --reject-with tcp-reset
iptables -A INPUT -s $PILOT -p icmp --icmp-type echo-request -m time --timestart $PILOT_START --timestop $PILOT_STOP --weekdays $PILOT_DAYS -j ACCEPT
iptables -A INPUT -s $PILOT -p icmp --icmp-type echo-request -j DROP
iptables -A INPUT -s $PILOT -p tcp --dport 80 -m time --timestart $PILOT_START --timestop $PILOT_STOP --weekdays $PILOT_DAYS -j ACCEPT
iptables -A INPUT -s $PILOT -p tcp --dport 80 -j REJECT --reject-with tcp-reset
iptables -A INPUT -s $STAF -p icmp --icmp-type echo-request -m time --timestart $STAF_START --timestop $STAF_STOP -j ACCEPT
iptables -A INPUT -s $STAF -p icmp --icmp-type echo-request -j DROP
iptables -A INPUT -s $STAF -p tcp --dport 80 -m time --timestart $STAF_START --timestop $STAF_STOP -j ACCEPT
iptables -A INPUT -s $STAF -p tcp --dport 80 -j REJECT --reject-with tcp-reset
iptables -S
EOF

wc -l /root/pen-pen-fw.sh; dash -n /root/pen-pen-fw.sh && echo OK
bash /root/pen-pen-fw.sh
```

Rule Dummy harus di paling atas tanpa `-m time`. Tiap rule `-m time` di `iptables -S` bakal muncul `--datestop 2038-01-19T03:14:07`, itu bawaan iptables.

Untuk uji di klien:
```bash
ping -c3 10.64.3.194
s=$(date +%s); echo | nc -w 5 10.64.3.194 80; echo "exit=$? durasi=$(( $(date +%s) - s ))s"
```

Ubah variabel jadwal sementara pakai `sed` untuk uji dua kondisi, lalu kembalikan ke jadwal asli:
```bash
# Kondisi semua cocok (Unit-01 & Lilith diterima, Spy ditolak)
sed -i 's/^PILOT_START=.*/PILOT_START="00:00"/; s/^PILOT_STOP=.*/PILOT_STOP="23:59"/; s/^PILOT_DAYS=.*/PILOT_DAYS="Mon,Tue,Wed,Thu,Fri,Sat,Sun"/; s/^STAF_START=.*/STAF_START="00:00"/; s/^STAF_STOP=.*/STAF_STOP="23:59"/' /root/pen-pen-fw.sh
bash /root/pen-pen-fw.sh > /dev/null; date -u

# Kembalikan ke jadwal asli setelah uji
sed -i 's/^PILOT_START=.*/PILOT_START="01:00"/; s/^PILOT_STOP=.*/PILOT_STOP="09:00"/; s/^PILOT_DAYS=.*/PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"/; s/^STAF_START=.*/STAF_START="10:00"/; s/^STAF_STOP=.*/STAF_STOP="16:00"/' /root/pen-pen-fw.sh
bash /root/pen-pen-fw.sh > /dev/null; head -5 /root/pen-pen-fw.sh; date -u
```
