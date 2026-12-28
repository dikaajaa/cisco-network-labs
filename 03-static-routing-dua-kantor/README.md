# Static Routing Dua Kantor

Menghubungkan dua kantor dengan network berbeda menggunakan dua router.
Static route dikonfigurasi manual di kedua router agar PC di Kantor A
bisa berkomunikasi dengan PC di Kantor B.

## Topologi

![Topologi](topologi.png)

| Perangkat | Keterangan |
| --- | --- |
| R1 | Router Kantor A |
| R2 | Router Kantor B |
| Switch-A | Switch Kantor A |
| Switch-B | Switch Kantor B |
| PC1, PC2 | Client Kantor A |
| PC3, PC4 | Client Kantor B |

Koneksi:
- R1 GigabitEthernet0/0 ke R2 GigabitEthernet0/0 (crossover)
- R1 GigabitEthernet0/1 ke Switch-A GigabitEthernet0/1
- R2 GigabitEthernet0/1 ke Switch-B GigabitEthernet0/1
- PC1 ke Switch-A FastEthernet0/1
- PC2 ke Switch-A FastEthernet0/2
- PC3 ke Switch-B FastEthernet0/1
- PC4 ke Switch-B FastEthernet0/2

## Pembagian IP Address

| Network | Alamat | Keterangan |
| --- | --- | --- |
| LAN Kantor A | 192.168.1.0/24 | Gateway 192.168.1.1 |
| LAN Kantor B | 192.168.2.0/24 | Gateway 192.168.2.1 |
| Antar-router | 10.0.0.0/30 | R1: 10.0.0.1, R2: 10.0.0.2 |

IP hasil DHCP:
- PC1: 192.168.1.10
- PC2: 192.168.1.11
- PC3: 192.168.2.10
- PC4: 192.168.2.11

Network /30 dipakai untuk jalur antar-router karena hanya
membutuhkan dua IP address.

## Konfigurasi R1

```text
enable
configure terminal
hostname R1
interface gigabitEthernet0/1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet0/0
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
ip dhcp excluded-address 192.168.1.1 192.168.1.9
ip dhcp pool KANTOR-A
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
exit
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
copy running-config startup-config
```

## Konfigurasi R2

```text
enable
configure terminal
hostname R2
interface gigabitEthernet0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet0/0
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
ip dhcp excluded-address 192.168.2.1 192.168.2.9
ip dhcp pool KANTOR-B
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
dns-server 8.8.8.8
exit
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
copy running-config startup-config
```

Semua PC diatur ke mode DHCP pada menu Desktop > IP Configuration.

## Static Route

Di R1:

```text
ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

Artinya, untuk menuju network Kantor B, paket dikirim
ke next-hop 10.0.0.2 yaitu R2.

Di R2:

```text
ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

Artinya, untuk menuju network Kantor A, paket dikirim
ke next-hop 10.0.0.1 yaitu R1.

Route harus dibuat dua arah. Tanpa route balik, paket bisa
sampai ke tujuan tetapi balasannya tidak bisa pulang.

## Verifikasi

```text
show ip interface brief
show ip route
show ip dhcp binding
ping 192.168.2.10
tracert 192.168.2.10
```

Hasil ping dari PC1 ke PC3 berhasil dengan TTL 126.
TTL berkurang dua karena paket melewati dua router.

Hasil tracert:
- Hop 1: 192.168.1.1 (R1)
- Hop 2: 10.0.0.2 (R2)
- Hop 3: 192.168.2.10 (PC3)

![Routing table R1](routing-table-r1.png)
![Routing table R2](routing-table-r2.png)
![Ping dan tracert](ping-tracert.png)

## Yang Dipelajari

- Router hanya mengetahui network yang terhubung langsung
  secara otomatis, ditandai huruf C pada routing table
- Network yang tidak terhubung langsung harus diajarkan
  menggunakan static route atau routing protocol
- Static route ditandai huruf S pada routing table
- Format static route adalah network tujuan, subnet mask,
  lalu IP next-hop
- Next-hop adalah IP router berikutnya, bukan IP tujuan akhir
- Static route harus dikonfigurasi dua arah agar komunikasi
  bisa berjalan pulang-pergi
- Network /30 efisien untuk koneksi point-to-point antar-router
  karena hanya menyediakan dua IP yang bisa dipakai
- Status interface up/down berarti interface lokal sudah aktif,
  tetapi perangkat di seberang belum siap
- TTL berkurang satu setiap melewati router