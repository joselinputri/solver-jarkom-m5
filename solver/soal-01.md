# Soal 1 - VLSM

Hitung pembagian prefix IP kelompok untuk 17 LAN dan 16 link antar-router, diurutkan dari kebutuhan host terbesar ke terkecil. Kebutuhan tiap LAN = jumlah host + 1 gateway (makanya Garden yang 14 host butuh 15 alamat → jadi `/27`, bukan `/28`). Kalau ukurannya sama, LAN duluan baru link.

Jalankan script ini di laptop (`python3 soal1.py 10.64.0.0/16`):

```python
#!/usr/bin/env python3
import sys, math, ipaddress as ip

BASE = ip.ip_network(sys.argv[1] if len(sys.argv) > 1 else "10.64.0.0/16")

LAN = [
  ("Switch-Quarters","Rei",[("Quarters",500)]),
  ("Switch-Comm","Hikari",[("Comm-Net",200)]),
  ("Switch-Hangar","Yui",[("Hangar-Crew",100)]),
  ("Switch-Bunker","Kensuke",[("Sachiel",55)]),
  ("Switch-Medic","Maya",[("Pen-Pen",1),("Medic-Bay",25)]),
  ("Switch-Relay","Kaworu",[("Relay-Node",25)]),
  ("Switch-Garden","Shinji",[("Garden-Staff",14)]),
  ("Switch-Dock","Mari",[("Dock-Crew",12)]),
  ("Switch-Lab","Ritsuko",[("Entry-Plug",3),("Dummy-Plug",2)]),
  ("Switch-Terminal","Fuyutsuki",[("Magi-Casper",1),("Magi-Balthasar",1),("Magi-Melchior",1)]),
  ("Switch-Cage","Misato",[("Unit-01",1),("Unit-02",1),("Unit-00",1)]),
  ("Switch-Dogma","Toji",[("Lilith",1),("Adam",1)]),
  ("Switch-Monolith","Shigeru",[("Zeruel",1),("Armisael",1)]),
  ("Switch-Radar","Makoto",[("Radar-Array",4)]),
  ("Switch-Archive","Asuka",[("Archive-Vault",1)]),
  ("Switch-Intel","Kaji",[("Spy",1)]),
  ("Switch-Cmd","Gendo",[("Tokyo3-Core",1)]),
]

LINK = [
  ("Gendo","Fuyutsuki"),("Gendo","Shigeru"),("Gendo","Misato"),("Gendo","Kaji"),
  ("Gendo","Yui"),("Gendo","Hikari"),("Gendo","Asuka"),("Yui","Shinji"),
  ("Yui","Rei"),("Yui","Mari"),("Hikari","Kaworu"),("Asuka","Kensuke"),
  ("Asuka","Ritsuko"),("Fuyutsuki","Maya"),("Fuyutsuki","Toji"),("Shigeru","Makoto")
]

items = []
for i,(sw,gw,cs) in enumerate(LAN):
  items.append(dict(kind="LAN",order=i,name=sw,gw=gw,cs=cs,need=sum(h for _,h in cs)+1))
for i,(a,b) in enumerate(LINK):
  items.append(dict(kind="LINK",order=100+i,name=f"{a}-{b}",a=a,b=b,need=2))

for it in items:
  it["pl"] = 32 - math.ceil(math.log2(it["need"] + 2))
items.sort(key=lambda x:(x["pl"], 0 if x["kind"]=="LAN" else 1, x["order"]))

cur = int(BASE.network_address)
for it in items:
  size = 2 ** (32 - it["pl"])
  cur = (cur + size - 1) // size * size
  it["net"] = ip.ip_network((cur, it["pl"]))
  cur += size
assert cur <= int(BASE.broadcast_address) + 1, "prefix kelompok kurang luas"

print(f"{'Network':<20}{'Gateway':<16}{'Broadcast':<16}{'Butuh':>6}{'Usable':>7}{'Pakai':>6}{'Sisa':>6} Keterangan")
for it in items:
  n = it["net"]; hosts = list(n.hosts()); usable = len(hosts)
  pakai = 1 + len(it["cs"]) if it["kind"]=="LAN" else 2
  ket = f'{it["name"]} ({it["gw"]})' if it["kind"]=="LAN" else f'link {it["name"]}'
  print(f"{str(n):<20}{str(hosts[0]):<16}{str(n.broadcast_address):<16}{it['need']:>6}{usable:>7}{pakai:>6}{usable-it['need']:>6} {ket}")
```

Outputnya 1 baris header + 33 baris subnet (17 LAN + 16 link), mulai dari `10.64.0.0/23` (`Switch-Quarters`) sampai `10.64.4.168/30` (`link Shigeru-Makoto`).

Untuk gambar pohon IP, lingkari subnet jalur **Dummy-Plug ke Armisael**:
- `Switch-Lab`
- `link Asuka-Ritsuko`
- `link Gendo-Asuka`
- `link Gendo-Shigeru`
- `Switch-Monolith`
