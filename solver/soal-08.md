# Soal 8 - Mengenali Kondisi Normal (Pen-Pen dan Tokyo3-Core)

Nyalakan listener sebelum kedua node dikasih firewall:
- Pen-Pen port 80 → balas `Welcome to Pen-Pen`
- Tokyo3-Core port 80 → balas `Welcome to Tokyo3-Core`
- Tokyo3-Core port 8080 → balas `syifa imutz` (atau `cadangan` di versi script tertentu)

---

Pen-Pen (`/root/pen-pen.sh`):

```bash
cat > /root/pen-pen.sh <<'EOF'
echo "nameserver 8.8.8.8" > /etc/resolv.conf
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y iptables netcat-traditional procps
update-alternatives --set nc /bin/nc.traditional
pkill -f "nc -l -p" 2>/dev/null
nohup bash -c 'while true; do echo "Welcome to $(hostname)" | nc -l -p 80 -q 1; done' >/dev/null 2>&1 &
sleep 1
ss -ltn
EOF

bash /root/pen-pen.sh
```

Tokyo3-Core (`/root/tokyo3-core.sh`):

```bash
cat > /root/tokyo3-core.sh <<'EOF'
echo "nameserver 8.8.8.8" > /etc/resolv.conf
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y iptables netcat-traditional procps
update-alternatives --set nc /bin/nc.traditional
pkill -f "nc -l -p" 2>/dev/null
nohup bash -c 'while true; do echo "Welcome to $(hostname)" | nc -l -p 80 -q 1; done' >/dev/null 2>&1 &
nohup bash -c 'while true; do echo "syifa imutz" | nc -l -p 8080 -q 1; done' >/dev/null 2>&1 &
sleep 1
ss -ltn
EOF

bash /root/tokyo3-core.sh
```

Tes dari Lilith (Lilith pakai Alpine `nc` busybox yang tidak mencetak `Connection refused`, jadi bukti port 22 langsung ditolak pakai exit code dan durasi):

```bash
ping -c3 10.64.3.194; ping -c3 10.64.4.106
echo | nc -w 2 10.64.3.194 80
echo | nc -w 2 10.64.4.106 80
echo | nc -w 2 10.64.4.106 8080

s=$(date +%s); nc -w 5 10.64.3.194 22; echo "exit=$? durasi=$(( $(date +%s) - s ))s"
s=$(date +%s); nc -w 5 10.64.4.106 22; echo "exit=$? durasi=$(( $(date +%s) - s ))s"
```

Port 22 di kedua node harus keluar `exit=1 durasi=0s` (kalau ARP belum hangat kadang sempat 3s, ulangi setelah ping).
