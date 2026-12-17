# PROJEK-Membuat-Jaringan-Sekolah-Terpisah
Di sekolah, data guru (nilai, soal ujian) tidak boleh bisa diakses siswa atau tamu. Proyek ini membagi satu router menjadi tiga jaringan, tanpa membeli tiga router.
SMAKOM15 ))) wlan1 [hAP lite] ether2 ── Laptop Guru (VLAN 10)
                              ))) siswa (VLAN 20)
                              ))) Tamu  (VLAN 30)
Fungsi tiap konfigurasi

1. wlan1 mode station. Router berperan seperti HP, yaitu menyambung ke Wi-Fi SMAKOM15 untuk mendapat internet. DHCP Client membuat router menerima IP dari Wi-Fi tersebut.

2. wlan2 dan wlan3 (Virtual AP). Dari satu antena dibuat dua Wi-Fi tambahan, yaitu siswa dan Tamu. Security Profile sekolah memberinya password WPA2.

3. Bridge (bridge1). Bertindak seperti switch yang mengumpulkan ether2, wlan2, dan wlan3.

4. VLAN. Sekat di dalam switch tersebut, sehingga ketiga kelompok tidak tercampur.

PVID menandai data yang masuk dari suatu port dengan nomor VLAN.
Untagged berarti tanda itu dilepas saat data keluar ke perangkat.
Tagged bridge1 membuat router tetap bisa melayani ketiga VLAN.
VLAN Filtering mengaktifkan penyekatannya.

5. IP Address. 192.168.10.1, .20.1, dan .30.1 menjadi gateway, yaitu pintu keluar tiap jaringan.

6. IP Pool dan DHCP Server. Pool adalah daftar IP yang tersedia, sedangkan DHCP Server membagikannya otomatis ke perangkat.

7. DNS. Menerjemahkan nama seperti google.com menjadi alamat IP.

8. NAT masquerade. SMAKOM15 hanya mengenal IP router. NAT "meminjamkan" IP itu ke semua perangkat di belakangnya agar bisa internetan.

9. Firewall Filter. Dibaca dari atas ke bawah:

No	Aturan	Fungsi
0	accept established, related	Balasan dari koneksi yang sudah diizinkan boleh lewat

1	Siswa → Guru drop	Melindungi data guru
2	Tamu → Guru drop	Melindungi data guru
3	Tamu → Siswa drop	Melindungi perangkat siswa

<img width="406" height="809" alt="Untitled" src="https://github.com/user-attachments/assets/e2ffcbb0-38fa-424b-8bf2-f0a2ab10a140" />
