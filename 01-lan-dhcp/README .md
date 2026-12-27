# LAN Kantor Kecil dengan DHCP

Membangun jaringan lokal sederhana dengan 1 router, 1 switch, dan 3 PC.
Router berfungsi sebagai default gateway sekaligus DHCP server, sehingga
semua PC mendapatkan IP address secara otomatis.

## Topologi

![Topologi](topologi.png)

| Perangkat | Keterangan |
| --- | --- |
| R1 | Router Cisco 2911, gateway dan DHCP server |
| Switch0 | Switch Cisco 2960 |
| PC0, PC1, PC2 | Client DHCP |

Koneksi:
- R1 GigabitEthernet0/0 ke Switch0 GigabitEthernet0/1
- PC0 ke Switch0 FastEthernet0/1
- PC1 ke Switch0 FastEthernet0/2
- PC2 ke Switch0 FastEthernet0/3

## Rencana IP Address

| Item | Alamat |
| --- | --- |
| Network | 192.168.10.0/24 |
| Default gateway | 192.168.10.1 |
| IP yang disisihkan | 192.168.10.1 - 192.168.10.9 |
| Pool DHCP | 192.168.10.10 - 192.168.10.254 |
| DNS server | 8.8.8.8 |
| PC0 | 192.168.10.10 |
| PC1 | 192.168.10.11 |
| PC2 | 192.168.10.12 |

## Konfigurasi Router

```text
enable
configure terminal
hostname R1
interface gigabitEthernet0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp pool LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
end
copy running-config startup-config
```

Semua PC diatur ke mode DHCP pada menu Desktop > IP Configuration.

## Verifikasi

```text
show ip interface brief
show ip dhcp binding
ping 192.168.10.1
ping 192.168.10.11
```

Hasil:
- Interface GigabitEthernet0/0 berstatus up/up
- DHCP membagikan 192.168.10.10, .11, dan .12 ke ketiga PC
- Ping ke gateway dan antar-PC berhasil, 0% packet loss

![Hasil ping](ping.png)
![DHCP binding](dhcp_binding.png)

## Yang Dipelajari

- Interface router secara default dalam keadaan shutdown,
  harus diaktifkan dengan perintah no shutdown
- excluded-address dipakai untuk menyisihkan IP gateway agar
  tidak ikut terbagi ke client
- default-router pada DHCP pool adalah default gateway
  yang diterima client
- show ip dhcp binding menampilkan IP yang sudah dibagikan
  beserta MAC address client
- Nilai TTL pada hasil ping bisa menunjukkan jenis perangkat
  yang membalas, 255 untuk perangkat Cisco dan 128 untuk PC
