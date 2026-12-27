# LAN Kantor Kecil dengan DHCP

Topologi: 1 Router 2911, 1 Switch 2960, 3 PC
Network: 192.168.10.0/24
Gateway: 192.168.10.1
DHCP pool: 192.168.10.10 - 192.168.10.254
DNS: 8.8.8.8

Yang dipelajari:
- Interface router default-nya shutdown, harus no shutdown
- excluded-address buat nyimpen IP gateway biar nggak kebagi ke PC
- Verifikasi pakai show ip interface brief dan show ip dhcp binding
- Tes koneksi pakai ping ke gateway dan antar-PC