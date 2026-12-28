# Dynamic Routing OSPF

Menghubungkan dua kantor menggunakan OSPF. Berbeda dengan
static route yang diketik manual, OSPF membuat router saling
bertukar informasi dan mempelajari network secara otomatis.

Topologi dan pembagian IP sama dengan Projek 3.
File projek ini dibuat dengan Save As dari Projek 3,
lalu static route dihapus.

## Topologi

![Topologi](topologi.png)

| Network | Alamat | Keterangan |
| --- | --- | --- |
| LAN Kantor A | 192.168.1.0/24 | Gateway 192.168.1.1 |
| LAN Kantor B | 192.168.2.0/24 | Gateway 192.168.2.1 |
| Antar-router | 10.0.0.0/30 | R1: 10.0.0.1, R2: 10.0.0.2 |
| Loopback R2 | 172.16.2.1/24 | Network tambahan untuk pengujian |

## Menghapus Static Route

Di R1:

```text
configure terminal
no ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
```

Di R2:

```text
configure terminal
no ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
```

Setelah static route dihapus, ping dari PC1 ke PC3 gagal lagi
karena router belum mengetahui network di kantor seberang.

## Konfigurasi OSPF R1

```text
configure terminal
router ospf 1
network 192.168.1.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
end
copy running-config startup-config
```

## Konfigurasi OSPF R2

```text
configure terminal
router ospf 1
network 192.168.2.0 0.0.0.255 area 0
network 10.0.0.0 0.0.0.3 area 0
end
copy running-config startup-config
```

Angka 1 pada `router ospf 1` adalah process ID.
Angka ini hanya berlaku lokal di router dan tidak harus
sama antar-router, walaupun di projek ini dibuat sama.

Area 0 adalah backbone area. Semua area OSPF lain
pada akhirnya harus terhubung ke area 0.

## Wildcard Mask

OSPF menggunakan wildcard mask, yaitu kebalikan subnet mask.

| Prefix | Subnet Mask | Wildcard Mask |
| --- | --- | --- |
| /24 | 255.255.255.0 | 0.0.0.255 |
| /30 | 255.255.255.252 | 0.0.0.3 |

Perintah `network` pada OSPF bukan berarti mengiklankan
network tersebut secara langsung. Perintah ini memilih
interface yang IP-nya cocok, lalu interface itu diaktifkan
untuk OSPF dan network-nya diiklankan ke neighbor.

## Verifikasi Neighbor

```text
show ip ospf neighbor
```

Hasil di R1:

```text
Neighbor ID     Pri   State       Dead Time   Address     Interface
192.168.2.1     1     FULL/BDR    00:00:39    10.0.0.2    GigabitEthernet0/0
```

Status FULL artinya kedua router sudah bertukar database
routing secara lengkap.

Neighbor ID 192.168.2.1 adalah Router ID milik R2.
Karena tidak ada loopback saat OSPF pertama aktif dan
Router ID tidak diatur manual, OSPF memilih IP interface
aktif tertinggi.

![OSPF neighbor](ospf-neighbor.png)

## Verifikasi Routing Table

```text
show ip route
```

Route hasil OSPF ditandai huruf O:

```text
O 192.168.2.0/24 [110/2] via 10.0.0.2
```

- 110 adalah Administrative Distance OSPF
- 2 adalah cost OSPF menuju network tersebut

Administrative Distance menentukan route mana yang
dipercaya jika ada beberapa sumber route ke tujuan yang sama.
Semakin kecil angkanya, semakin dipercaya.

| Sumber Route | Administrative Distance |
| --- | --- |
| Connected | 0 |
| Static | 1 |
| OSPF | 110 |

![Routing table OSPF](routing-table-ospf.png)

## Pengujian Ping

Dari PC1:

```text
ping 192.168.2.10
tracert 192.168.2.10
```

Ping berhasil dengan TTL 126 dan jalur yang sama
seperti saat menggunakan static route.

![Ping OSPF](ping-ospf.png)

## Membuktikan OSPF Belajar Sendiri

Network baru ditambahkan di R2 menggunakan loopback,
tanpa mengubah konfigurasi R1 sama sekali.

Di R2:

```text
configure terminal
interface loopback0
ip address 172.16.2.1 255.255.255.0
exit
router ospf 1
network 172.16.2.0 0.0.0.255 area 0
end
copy running-config startup-config
```

Beberapa detik kemudian, R1 otomatis mempelajari route baru:

```text
O 172.16.2.1/32 [110/2] via 10.0.0.2
```

Route muncul sebagai /32 karena OSPF memperlakukan
interface loopback sebagai host route secara default,
sehingga yang diiklankan hanya IP loopback itu sendiri.

Ping dari PC1 ke loopback R2 berhasil:

```text
ping 172.16.2.1
```

TTL balasannya 254. PC Windows memulai TTL dari 128,
sedangkan router Cisco memulai TTL dari 255. Balasan
dibuat oleh R2 dan hanya melewati R1 saat kembali,
sehingga TTL berkurang satu menjadi 254.

![Ping loopback](ping-loopback.png)

## Static Route vs OSPF

| Aspek | Static Route | OSPF |
| --- | --- | --- |
| Cara belajar | Diketik manual | Otomatis dari neighbor |
| Network baru | Harus tambah route manual | Langsung diiklankan |
| Jalur putus | Tidak bisa cari jalan lain | Menghitung ulang jalur |
| Skala besar | Merepotkan | Cocok |
| Administrative Distance | 1 | 110 |

## Yang Dipelajari

- OSPF membuat router bertukar informasi routing secara otomatis
- Status neighbor FULL berarti database routing sudah sinkron
- Route OSPF ditandai huruf O pada routing table
- OSPF menggunakan wildcard mask, kebalikan subnet mask
- Perintah network memilih interface yang menjalankan OSPF
- Router ID dipilih dari IP interface aktif tertinggi
  jika tidak diatur manual
- Administrative Distance OSPF adalah 110
- Cost OSPF dihitung berdasarkan bandwidth
- Loopback diiklankan OSPF sebagai host route /32
- Network baru cukup ditambahkan di satu router,
  router lain mempelajarinya sendiri
- TTL awal berbeda tergantung perangkat pengirim