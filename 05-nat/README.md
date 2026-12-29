# NAT dan Akses Internet

Menghubungkan Kantor A dan Kantor B ke internet melalui
satu IP publik menggunakan NAT overload (PAT) di R1.

Topologi dasar sama dengan Projek 4, ditambah router ISP
dan satu server yang berperan sebagai server internet.
File projek ini dibuat dengan Save As dari Projek 4.

## Topologi

![Topologi](topologi.png)

| Network | Alamat | Keterangan |
| --- | --- | --- |
| LAN Kantor A | 192.168.1.0/24 | Gateway 192.168.1.1 |
| LAN Kantor B | 192.168.2.0/24 | Gateway 192.168.2.1 |
| Antar-router | 10.0.0.0/30 | R1: 10.0.0.1, R2: 10.0.0.2 |
| R1 ke ISP | 200.0.0.0/30 | R1: 200.0.0.1, ISP: 200.0.0.2 |
| ISP ke Server | 203.0.113.0/24 | ISP: 203.0.113.1, Server: 203.0.113.10 |

200.0.0.1 adalah satu-satunya IP publik yang diberikan ISP.
Semua PC di kedua kantor berbagi IP ini untuk akses internet.

## Jenis Kabel

| Link | Kabel | Alasan |
| --- | --- | --- |
| R1 ke ISP | Copper Cross-Over | Perangkat sejenis, router ke router |
| ISP ke Server | Copper Straight-Through | Perangkat beda jenis |

Port GigabitEthernet sebenarnya punya Auto-MDIX sehingga
Straight-Through antar-router pun tetap berfungsi.
Cross-Over dipakai mengikuti aturan teori klasik.

## Konfigurasi ISP

```text
enable
configure terminal
hostname ISP
interface gigabitethernet0/0
ip address 200.0.0.2 255.255.255.252
no shutdown
exit
interface gigabitethernet0/1
ip address 203.0.113.1 255.255.255.0
no shutdown
end
copy running-config startup-config
```

## Konfigurasi Server Internet

Di tab Desktop, IP Configuration, pilih Static:

| Pengaturan | Nilai |
| --- | --- |
| IPv4 Address | 203.0.113.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 203.0.113.1 |
| DNS Server | 0.0.0.0 |

Catatan troubleshooting: awalnya server masih mode DHCP
dan gagal mendapatkan IP, sehingga ISP tidak bisa ping
ke server. Setelah diubah ke Static, ping berhasil.

## Interface R1 ke ISP

```text
configure terminal
interface gigabitethernet0/2
ip address 200.0.0.1 255.255.255.252
no shutdown
end
```

## Default Route di R1

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 200.0.0.2
end
```

Hasilnya di routing table:

```text
Gateway of last resort is 200.0.0.2 to network 0.0.0.0
S* 0.0.0.0/0 [1/0] via 200.0.0.2
```

Default route artinya: jika tujuan tidak dikenal,
kirim paket ke ISP. Tanda bintang menunjukkan route ini
adalah gateway of last resort.

## Masalah Sebelum NAT

Setelah default route dipasang:

- Ping dari R1 ke 203.0.113.10 berhasil
- Ping dari PC1 ke 203.0.113.10 gagal

Paket PC1 sebenarnya sampai ke server, tetapi server
membalas ke 192.168.1.10. ISP tidak mengetahui network
private tersebut, sehingga balasan tidak pernah kembali.

IP private seperti 192.168.x.x memang tidak boleh
beredar di internet. Di sinilah NAT dibutuhkan.

## Konfigurasi NAT di R1

```text
configure terminal
access-list 1 permit 192.168.1.0 0.0.0.255
access-list 1 permit 192.168.2.0 0.0.0.255
interface gigabitethernet0/1
ip nat inside
exit
interface gigabitethernet0/0
ip nat inside
exit
interface gigabitethernet0/2
ip nat outside
exit
ip nat inside source list 1 interface gigabitethernet0/2 overload
end
copy running-config startup-config
```

Penjelasan:

- access-list 1 menentukan IP private mana saja yang
  boleh diterjemahkan, yaitu LAN Kantor A dan Kantor B
- ip nat inside dipasang di interface yang menghadap
  jaringan lokal. Ada dua karena trafik Kantor B masuk
  ke R1 lewat GigabitEthernet0/0
- ip nat outside dipasang di interface yang menghadap internet
- overload membuat semua PC berbagi satu IP publik,
  dibedakan menggunakan nomor port. Inilah PAT
  (Port Address Translation)

## Mengiklankan Default Route ke R2

Awalnya PC3 di Kantor B tetap gagal ping ke internet
dengan pesan Destination host unreachable dari 192.168.2.1.
R2 belum mengetahui jalan keluar karena OSPF hanya
mengiklankan network yang dikenalnya.

Solusinya, R1 mengiklankan default route-nya lewat OSPF:

```text
configure terminal
router ospf 1
default-information originate
end
copy running-config startup-config
```

R2 kemudian mempelajari route baru:

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.0.1
```

E2 artinya route eksternal, yaitu route dari luar OSPF
yang disuntikkan ke dalam OSPF. Default route di R1
asalnya static route, sehingga statusnya eksternal.

![Default route OSPF](default-route-ospf.png)

## Pengujian

Ping dari PC1 ke server internet berhasil dengan TTL 126,
karena balasan melewati ISP dan R1.

![Ping internet PC1](ping-internet-pc1.png)

Ping dari PC3 berhasil dengan TTL 125,
karena balasan melewati ISP, R1, dan R2.

![Ping internet PC3](ping-internet-pc3.png)

Web server juga bisa dibuka dari browser PC3
menggunakan alamat http://203.0.113.10, membuktikan
NAT bekerja untuk trafik TCP port 80, bukan hanya ICMP.

![Web server](web-server.png)

## Tabel NAT

Di R1:

```text
show ip nat translations
```

Contoh hasil saat PC3 membuka web:

```text
Pro Inside global       Inside local        Outside local       Outside global
tcp 200.0.0.1:1028      192.168.2.10:1028   203.0.113.10:80     203.0.113.10:80
```

- Inside local: IP asli PC di jaringan lokal
- Inside global: IP PC di mata internet setelah diterjemahkan
- Outside global: IP server tujuan

Nomor port membedakan satu koneksi dengan koneksi lain,
sehingga banyak PC bisa berbagi satu IP publik
tanpa balasannya tertukar.

![NAT translations](nat-translations.png)

## Yang Dipelajari

- IP private tidak bisa beredar di internet
- Default route adalah jalan keluar untuk tujuan tak dikenal
- NAT menerjemahkan IP private menjadi IP publik
- PAT (overload) membedakan koneksi menggunakan nomor port
- Interface NAT dibagi menjadi inside dan outside
- ACL menentukan IP mana saja yang boleh diterjemahkan
- Trafik dari kantor lain juga harus masuk lewat
  interface inside agar ikut diterjemahkan
- Default route bisa diiklankan ke router lain lewat OSPF
  dengan perintah default-information originate
- Route hasil suntikan dari luar OSPF berstatus eksternal (E2)
- Router ke router memakai kabel Cross-Over,
  beda perangkat memakai Straight-Through