# VLAN, Trunk, dan Router-on-a-Stick

Membagi satu switch menjadi dua jaringan terpisah
menggunakan VLAN, lalu menghubungkan keduanya
melalui router dengan satu kabel trunk.

- VLAN 10 (SALES): PC1 dan PC2
- VLAN 20 (HR): PC3 dan PC4

PC antar-VLAN tidak bisa berkomunikasi langsung
walaupun terhubung ke switch yang sama.
Komunikasi harus melewati router.

## Topologi

![Topologi](topologi.png)

| Perangkat | Port Switch | VLAN | Alamat IP | Gateway |
| --- | --- | --- | --- | --- |
| PC1 | Fa0/1 | 10 | 192.168.10.10 | 192.168.10.1 |
| PC2 | Fa0/2 | 10 | 192.168.10.11 | 192.168.10.1 |
| PC3 | Fa0/3 | 20 | 192.168.20.10 | 192.168.20.1 |
| PC4 | Fa0/4 | 20 | 192.168.20.11 | 192.168.20.1 |

| VLAN | Nama | Network | Gateway |
| --- | --- | --- | --- |
| 10 | SALES | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |

Kabel R1 Gig0/0 ke S1 Gig0/1 adalah trunk.
Kabel lain adalah access port untuk PC.

## Membuat VLAN

Di switch S1:

```text
enable
configure terminal
hostname S1
vlan 10
name SALES
exit
vlan 20
name HR
exit
end
show vlan brief
```

Secara bawaan semua port berada di VLAN 1.
VLAN yang baru dibuat belum memiliki port sama sekali
sampai port dimasukkan secara manual.

## Memasukkan Port ke VLAN

```text
configure terminal
interface range fa0/1-2
switchport mode access
switchport access vlan 10
exit
interface range fa0/3-4
switchport mode access
switchport access vlan 20
exit
end
show vlan brief
```

![VLAN brief](vlan-brief.png)

Access port hanya membawa satu VLAN dan digunakan
untuk perangkat akhir seperti PC.

Setelah langkah ini, PC1 dan PC2 berada di satu
broadcast domain, sedangkan PC3 dan PC4 berada
di broadcast domain yang lain. Broadcast dari VLAN 10
tidak akan pernah sampai ke VLAN 20.

## Konfigurasi Trunk

Port switch yang menuju router dijadikan trunk:

```text
configure terminal
interface gig0/1
switchport mode trunk
exit
end
show interfaces trunk
```

![Trunk](trunk.png)

Berbeda dengan access port, trunk membawa banyak VLAN
sekaligus melalui satu kabel. Setiap frame diberi label
nomor VLAN menggunakan standar 802.1Q (tagging),
sehingga perangkat di ujung lain tahu frame tersebut
berasal dari VLAN mana.

Catatan: hasil show interfaces trunk akan kosong
selama interface router di ujung lain masih shutdown.
Trunk baru aktif setelah link-nya hidup.

## Konfigurasi Router-on-a-Stick

Satu interface fisik router dipecah menjadi
dua subinterface, masing-masing menjadi gateway
untuk satu VLAN:

```text
enable
configure terminal
hostname R1
interface gig0/0
no shutdown
exit
interface gig0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
interface gig0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
end
copy running-config startup-config
```

Interface fisik Gig0/0 tidak diberi alamat IP,
hanya dinyalakan. Alamat gateway berada
di subinterface.

Angka di belakang titik pada nama subinterface
sebenarnya bebas, tetapi disamakan dengan nomor VLAN
agar mudah dibaca. Yang menentukan VLAN adalah
perintah encapsulation dot1Q.

Teknik ini disebut router-on-a-stick karena router
terhubung ke switch hanya dengan satu kabel,
tetapi melayani banyak VLAN sekaligus.

Jangan lupa menyimpan konfigurasi switch juga:

```text
copy running-config startup-config
```

## Pengujian

Tiga ping dari PC1:

```text
ping 192.168.10.11
ping 192.168.10.1
ping 192.168.20.10
```

Hasilnya:

| Tujuan | TTL | Penjelasan |
| --- | --- | --- |
| PC2 (192.168.10.11) | 128 | Sesama VLAN, hanya lewat switch |
| Gateway (192.168.10.1) | 255 | Dijawab router itu sendiri |
| PC3 (192.168.20.10) | 127 | Beda VLAN, melewati router sekali |

![Ping inter-VLAN](ping-intervlan.png)

Pada ping ke PC3, request pertama timeout.
Ini wajar karena router perlu melakukan ARP
untuk mencari alamat MAC PC3 terlebih dahulu.

Alur paket dari PC1 ke PC3:

1. PC1 melihat PC3 berada di network berbeda,
   jadi paket dikirim ke gateway 192.168.10.1
2. Switch meneruskan frame melalui trunk
   dengan label VLAN 10
3. Router menerima di subinterface Gig0/0.10,
   lalu memindahkannya ke Gig0/0.20
4. Paket turun kembali melalui trunk yang sama,
   kali ini dengan label VLAN 20
5. Switch meneruskan ke PC3 melalui Fa0/3

Jadi paket naik dan turun melalui kabel yang sama.

## Yang Dipelajari

- VLAN membagi satu switch menjadi beberapa
  jaringan dan broadcast domain terpisah
- Setiap VLAN membutuhkan network dan gateway sendiri
- Access port membawa satu VLAN untuk perangkat akhir
- Trunk membawa banyak VLAN melalui satu kabel
  dengan tagging 802.1Q
- Router-on-a-stick menggunakan subinterface
  sebagai gateway untuk tiap VLAN
- Interface fisik router tidak diberi IP,
  IP berada di subinterface
- Komunikasi antar-VLAN selalu melewati router
  atau switch layer 3
- Nilai TTL menunjukkan berapa kali paket
  melewati router