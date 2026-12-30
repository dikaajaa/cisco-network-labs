# DHCP dan DNS

Membuat jaringan lokal di mana PC mendapatkan IP secara
otomatis dari DHCP server, dan bisa mengakses web server
menggunakan nama domain melalui DNS.

Satu server menjalankan tiga layanan sekaligus:
DHCP, DNS, dan HTTP (web).

## Topologi

![Topologi](topologi.png)

| Perangkat | Alamat IP | Keterangan |
| --- | --- | --- |
| R1 | 192.168.10.1 | Gateway |
| Server | 192.168.10.2 | DHCP, DNS, dan web server |
| PC1 | 192.168.10.100 | Dari DHCP |
| PC2 | 192.168.10.101 | Dari DHCP |

Network yang digunakan: 192.168.10.0/24.

Semua kabel menggunakan Copper Straight-Through
karena menghubungkan perangkat yang berbeda jenis.

## Konfigurasi Router

```text
enable
configure terminal
hostname R1
interface gigabitethernet0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
end
copy running-config startup-config
```

Router di projek ini hanya berperan sebagai gateway.
DHCP dijalankan oleh server, bukan router.

## Konfigurasi IP Server

Di tab Desktop, IP Configuration, pilih Static:

| Pengaturan | Nilai |
| --- | --- |
| IPv4 Address | 192.168.10.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| DNS Server | 192.168.10.2 |

Server harus memakai IP static karena PC perlu tahu
pasti ke mana harus meminta IP dan bertanya DNS.
DNS server menunjuk ke dirinya sendiri karena
server inilah yang menjalankan layanan DNS.

## Konfigurasi DHCP

Di Server, tab Services, menu DHCP:

| Pengaturan | Nilai |
| --- | --- |
| Service | On |
| Pool Name | serverPool |
| Default Gateway | 192.168.10.1 |
| DNS Server | 192.168.10.2 |
| Start IP Address | 192.168.10.100 |
| Subnet Mask | 255.255.255.0 |
| Maximum Number of Users | 50 |

![DHCP pool](dhcp-pool.png)

Pool dimulai dari 192.168.10.100 sampai 192.168.10.149.
Alamat .1 milik router dan .2 milik server sengaja
tidak dimasukkan ke pool agar tidak bentrok
dengan perangkat yang IP-nya static.

Selain alamat IP, DHCP juga memberikan subnet mask,
default gateway, dan alamat DNS server ke PC.
Jadi PC tidak perlu dikonfigurasi apa pun secara manual.

## Mengaktifkan DHCP di PC

Di PC, tab Desktop, IP Configuration, pilih DHCP.
Setelah muncul tulisan DHCP request successful:

- PC1 mendapatkan 192.168.10.100
- PC2 mendapatkan 192.168.10.101

![DHCP PC1](dhcp-pc1.png)

Alamat diberikan berurutan sesuai urutan PC meminta.

## Konfigurasi DNS

Di Server, tab Services, menu DNS:

| Pengaturan | Nilai |
| --- | --- |
| DNS Service | On |
| Name | www.kantor.local |
| Type | A Record |
| Address | 192.168.10.2 |

Lalu klik Add.

![DNS record](dns-record.png)

A Record adalah catatan yang memetakan nama domain
ke alamat IPv4. Dalam hal ini www.kantor.local
dipetakan ke 192.168.10.2, yaitu server itu sendiri
yang juga menjalankan layanan web (HTTP).

## Pengujian

Ping menggunakan nama domain dari PC1:

```text
ping www.kantor.local
```

Hasilnya:

```text
Pinging www.kantor.local [192.168.10.2] with 32 bytes of data:
Reply from 192.168.10.2: bytes=32 time<1ms TTL=128
```

Baris pertama membuktikan DNS berhasil menerjemahkan
nama menjadi IP sebelum ping dijalankan.
TTL 128 menunjukkan server berada di LAN yang sama,
sehingga balasan tidak melewati router sama sekali.

![Ping DNS](ping-dns.png)

Web server juga bisa dibuka dari browser PC1
menggunakan alamat http://www.kantor.local.

![Web domain](web-domain.png)

## Cara Kerja

Saat PC dinyalakan dan memilih DHCP, PC belum punya IP,
sehingga ia berteriak ke seluruh jaringan (broadcast)
mencari DHCP server. Server menjawab dengan tawaran IP
beserta gateway dan DNS. Proses ini dikenal sebagai DORA:

- Discover: PC mencari DHCP server
- Offer: server menawarkan alamat IP
- Request: PC meminta alamat yang ditawarkan
- Acknowledge: server mengesahkan

Saat pengguna mengetik www.kantor.local di browser,
PC bertanya dulu ke DNS server (192.168.10.2)
berapa IP nama tersebut. Setelah mendapat jawaban
192.168.10.2, barulah PC menghubungi web server
menggunakan alamat IP itu.

## Yang Dipelajari

- DHCP memberikan IP secara otomatis beserta
  subnet mask, gateway, dan DNS
- Server layanan harus memakai IP static
- Pool DHCP tidak boleh mencakup IP static
  yang sudah dipakai perangkat lain
- DNS menerjemahkan nama domain menjadi alamat IP
- A Record memetakan nama ke alamat IPv4
- Satu server bisa menjalankan banyak layanan sekaligus
- PC mengetahui alamat DNS server dari DHCP,
  bukan dari konfigurasi manual