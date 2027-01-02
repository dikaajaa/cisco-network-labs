# DHCP Relay antar-VLAN

Memberikan alamat IP secara otomatis ke PC
di dua VLAN berbeda menggunakan satu server DHCP.

Server berada di VLAN 20. PC di VLAN 20 bisa
meminta IP secara langsung, tetapi PC di VLAN 10
tidak bisa karena broadcast DHCP tidak dapat
melewati batas VLAN. Masalah ini diselesaikan
dengan DHCP relay di router.

Projek ini melanjutkan topologi Projek 7.

## Topologi

![Topologi](topologi.png)

| Perangkat | Port Switch | VLAN | Alamat IP |
| --- | --- | --- | --- |
| PC1 | Fa0/1 | 10 | DHCP |
| PC2 | Fa0/2 | 10 | DHCP |
| PC3 | Fa0/3 | 20 | DHCP |
| PC4 | Fa0/4 | 20 | DHCP |
| DHCP-SRV | Fa0/5 | 20 | 192.168.20.100 |
| R1 | Gig0/1 | Trunk | Subinterface .10 dan .20 |

| VLAN | Nama | Network | Gateway |
| --- | --- | --- | --- |
| 10 | SALES | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |

## Menambah Server DHCP

Server disambungkan ke Fa0/5 dan dimasukkan
ke VLAN 20:

```text
configure terminal
interface fa0/5
switchport mode access
switchport access vlan 20
exit
end
show vlan brief
```

Alamat IP server diatur statis melalui
Desktop > IP Configuration:

| IP Address | Subnet Mask | Default Gateway |
| --- | --- | --- |
| 192.168.20.100 | 255.255.255.0 | 192.168.20.1 |

Server harus memakai IP statis karena alamatnya
akan dirujuk oleh konfigurasi relay di router.
Kalau IP server berubah, relay akan menunjuk
ke alamat yang salah.

## Membuat Pool DHCP

Di DHCP-SRV > Services > DHCP, service dinyalakan
dan dibuat dua pool:

![Pool DHCP](dhcp-pool.png)

| Pool | Gateway | DNS | Start IP | Maks User |
| --- | --- | --- | --- | --- |
| VLAN10 | 192.168.10.1 | 8.8.8.8 | 192.168.10.10 | 50 |
| serverPool | 192.168.20.1 | 8.8.8.8 | 192.168.20.10 | 50 |

Subnet mask kedua pool adalah 255.255.255.0.

Server tetap bisa membagikan alamat 192.168.10.x
walaupun alamatnya sendiri 192.168.20.100.
Pool hanyalah daftar alamat yang dibagikan,
tidak harus satu network dengan server.

Start IP dimulai dari .10 dengan maksimal 50 user,
sehingga range pool adalah .10 sampai .59.
Alamat server .100 berada di luar range dan tidak
akan terbagi ke PC.

Catatan Packet Tracer: pool bawaan bernama
serverPool tidak bisa dihapus. Pool tersebut diubah
isinya menjadi pool untuk VLAN 20, lalu pool VLAN20
buatan sendiri dihapus. Dua pool dengan range yang
tumpang tindih berbahaya karena server dapat
membagikan alamat yang sama ke dua PC berbeda.

## Masalah: DHCP Gagal di VLAN 10

PC diubah ke DHCP melalui
Desktop > IP Configuration > DHCP.

PC3 di VLAN 20 langsung mendapatkan alamat IP
karena satu broadcast domain dengan server.

PC1 di VLAN 10 gagal:

![DHCP gagal](dhcp-gagal.png)

Penyebabnya, permintaan DHCP pertama (Discover)
dikirim sebagai broadcast. Broadcast hanya beredar
di dalam satu VLAN dan tidak diteruskan router.
Server di VLAN 20 tidak pernah mendengar
permintaan dari PC1.

## Solusi: DHCP Relay

Satu perintah ditambahkan di subinterface VLAN 10
pada router R1:

```text
configure terminal
interface gig0/0.10
ip helper-address 192.168.20.100
exit
end
copy running-config startup-config
```

Helper hanya dipasang di subinterface .10 karena
VLAN 20 sudah satu broadcast domain dengan server
dan tidak membutuhkan perantara.

Cara kerjanya:

1. PC1 mengirim DHCP Discover sebagai broadcast
   di VLAN 10
2. Router mendengar broadcast tersebut di
   subinterface Gig0/0.10
3. Router meneruskannya sebagai unicast langsung
   ke server 192.168.20.100
4. Router menyisipkan alamatnya sendiri,
   192.168.10.1, ke field giaddr
5. Server membaca giaddr dan tahu permintaan
   berasal dari network 192.168.10.0
6. Server mengambil alamat dari pool VLAN10
7. Balasan dikirim kembali melalui router ke PC1

Field giaddr adalah bagian terpenting. Tanpa itu,
server hanya melihat permintaan datang dari arah
VLAN 20 dan akan membagikan alamat yang salah.

## Hasil

Setelah relay dipasang, PC1 diminta mengulang
permintaan DHCP dengan mengklik Static lalu DHCP.
Hasilnya berhasil:

![DHCP berhasil](dhcp-berhasil.png)

| Kolom | Nilai |
| --- | --- |
| IP Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| DNS Server | 8.8.8.8 |

PC1 mendapatkan alamat dari pool VLAN10 walaupun
servernya berada di VLAN 20.

PC2 dan PC4 juga diubah menjadi DHCP, lalu
dilakukan pengujian dari PC1:

```text
ping 192.168.20.100
```

Ping berhasil, membuktikan routing antar-VLAN
tetap berjalan setelah semua PC memakai IP dinamis.

## Yang Dipelajari

- DHCP Discover dikirim sebagai broadcast
- Broadcast tidak dapat melewati batas VLAN
  maupun router
- Satu server DHCP dapat melayani banyak VLAN
  dengan pool terpisah untuk tiap network
- Pool DHCP tidak harus satu network dengan server
- Server DHCP harus memakai alamat IP statis
- ip helper-address mengubah router menjadi
  DHCP relay
- Relay meneruskan broadcast menjadi unicast
  ke alamat server yang ditentukan
- Field giaddr memberi tahu server network asal
  permintaan, sehingga pool yang dipilih benar
- Range pool harus dirancang agar tidak menabrak
  alamat statis seperti server dan gateway
- Dua pool yang tumpang tindih dapat menyebabkan
  alamat IP ganda