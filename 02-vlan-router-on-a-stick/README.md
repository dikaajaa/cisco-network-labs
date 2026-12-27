# VLAN dan Router-on-a-Stick

Membangun jaringan dengan dua divisi dalam satu switch menggunakan VLAN.
Router-on-a-Stick dipakai agar kedua VLAN tetap bisa berkomunikasi
melalui sub-interface pada router. DHCP juga dipisah per VLAN.

## Topologi

![Topologi](topologi.png)

| Perangkat | Keterangan |
| --- | --- |
| R1 | Router Cisco 2911, gateway dan DHCP server |
| Switch0 | Switch Cisco 2960 |
| PC1 | Client VLAN 10 |
| PC2 | Client VLAN 20 |
| PC3 | Client VLAN 10 |

Koneksi:
- R1 GigabitEthernet0/0 ke Switch0 GigabitEthernet0/1 (trunk)
- PC1 ke Switch0 FastEthernet0/1
- PC2 ke Switch0 FastEthernet0/2
- PC3 ke Switch0 FastEthernet0/3

## Pembagian VLAN dan IP Address

| VLAN | Nama | Network | Gateway | Client |
| --- | --- | --- | --- | --- |
| 10 | SALES | 192.168.10.0/24 | 192.168.10.1 | PC1, PC3 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | PC2 |

IP hasil DHCP:
- PC1: 192.168.10.10
- PC2: 192.168.20.10
- PC3: 192.168.10.11

## Konfigurasi Switch

```text
enable
configure terminal
vlan 10
name SALES
exit
vlan 20
name IT
exit
interface fastEthernet0/1
switchport mode access
switchport access vlan 10
exit
interface fastEthernet0/2
switchport mode access
switchport access vlan 20
exit
interface fastEthernet0/3
switchport mode access
switchport access vlan 10
exit
interface gigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 10,20
end
copy running-config startup-config
```

## Konfigurasi Router

```text
enable
configure terminal
hostname R1
interface gigabitEthernet0/0
no shutdown
exit
interface gigabitEthernet0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gigabitEthernet0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.20.1 192.168.20.9
ip dhcp pool SALES
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8
exit
ip dhcp pool IT
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8
end
copy running-config startup-config
```

Semua PC diatur ke mode DHCP pada menu Desktop > IP Configuration.

## Verifikasi

```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip dhcp binding
ping 192.168.20.10
tracert 192.168.20.10
```

Hasil:
- PC1 dan PC3 berada di VLAN 10, PC2 di VLAN 20
- DHCP memberikan network yang berbeda sesuai VLAN client
- Ping dari PC1 ke PC2 berhasil melewati router
- Tracert menunjukkan hop pertama 192.168.10.1,
  membuktikan paket melewati router untuk berpindah VLAN
- TTL berkurang dari 128 menjadi 127 karena melewati satu router

![VLAN](vlan.png)
![DHCP binding](dhcp-binding.png)
![Tracert](tracert.png)

## Yang Dipelajari

- Satu switch bisa dipisah menjadi beberapa jaringan virtual
  menggunakan VLAN
- Port access hanya membawa satu VLAN, sedangkan port trunk
  bisa membawa banyak VLAN sekaligus
- show interfaces trunk hanya menampilkan trunk yang sudah aktif,
  jadi bisa kosong kalau interface router masih shutdown
- Administrative Mode menunjukkan konfigurasi port,
  Operational Mode menunjukkan keadaan port saat ini
- Interface fisik router tidak diberi IP pada Router-on-a-Stick,
  IP gateway dipasang di sub-interface
- encapsulation dot1Q menghubungkan sub-interface dengan VLAN tertentu
- Router memilih DHCP pool berdasarkan sub-interface tempat
  request DHCP diterima