<h1 align="center">
ARP Spoofing & Anomaly Detection
</h1>

## Ringkasan
Address Resolution Protocol (ARP) biasanya digunakan oleh Hacker untuk melakukan Man in The Midlle Attack (MITM)
dan Denial Of Service (DOS) jenis serangan ini mudah di deteksi melalui teknik Packet Sniffing karena penyerang
menggunakan Broadcast dan tidak diarahkan secara spesifik ke host.
### Cara Kerja Address Resolution Protocol
<p align="center">
<img width="400" alt="image" src="https://github.com/user-attachments/assets/4ea7dafc-10e3-4dca-84fa-b081ef7c27d6" />
</p>

- PC A ingin mengirim data ke PC B, untuk melakukan itu PC A harus mengetahui Mac Address dari PC B
- PC A memeriksa data di ARP Cache, apakah ada Mac Address PC B disana
- Jika tidak ada maka PC A akan membuat pesan Broadcast di semua Client yang terhubung di lokal net dengan pesan "Siapa yang memiliki IP PC B"
- PC B menjawab dengan balasan ARP "Hai, PC A, IP saya adalah XXXX dan Mac Address saya adalah aa:aa:aa:aa:aa:aa"
- Setelah menerima respons ini, PC A memperbarui cache ARP-nya dengan pemetaan IP ke MAC yang baru
- Terkadang, sebuah host mungkin memasang antarmuka baru, atau alamat IP yang sebelumnya dialokasikan ke host tersebut
mungkin kedaluwarsa, sehingga memerlukan pembaruan dan pemetaan ulang cache ARP. Kejadian seperti itu dapat menimbulkan
komplikasi ketika kita menganalisis lalu lintas jaringan kita.

### ARP Poisoning & Spoofing
<p align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/33ddf2c0-e008-4966-82ae-195c0883027d" />
</p>

serangan ini adalah penyerang yang menipu client dan router dengan menyamar sebagai client ke router lalu menyamar sebagai router ke client
- Penyerang Mengirim pesan ARP Palsu ke router dan Ke korban
- pesan ARP palsu ke PC korban adalah IP Gateway (Router) dengan Mac Address Penyerang
- pesan ARP palsu ke Router adalah IP PC korban dengan Mac Address Penyerang
- Setelah berhasil semua paket dari PC korban ke router maupun sebaliknya akan belok ke Penyerang
- di fase ini penyerang Packet Sniffing (MITM) atau melakukan Denial Of Service maupun DNS Spoofing

### Menangkal ARP Poisoning & Spoofing
- Static ARP Entries (Endpoint Client): Menulis Manual IP&Mac Address sehingga jika ada yang mengaku sebagai Router tidak akan diterima
- Switch and Router Port Security (Router/Switch): Membatasi jumlah Mac yang dapat menggunakan Port fisik misal 1 atau lebih jika ada perangkat tambahan

### Mendeteksi ARP Spoofing atau Poisoning
```wireshark filter
arp.opcode
```
<p align="center">
<img width="1596" height="736" alt="image" src="https://github.com/user-attachments/assets/cb901785-f445-4d9e-8038-2a5da429bbb1" />
</p>

Indikator penting yang harus dipantau adalah anomali apapun dalam Network Traffic yang berasal dari host tertentu. Misal, host yang terus terusan Broadcast ARP request dan reply ke host lain bisa menjadi tanda ARP Spoofing

Dalam kasus ini kita mengidentifikasi bahwa alamat MAC 08:00:27:53:0C:BA mencurigakan. Untuk memastikan hal ini, kita dapat mempersempit analisis hanya untuk memeriksa interaksi Request maupun Reply antara Router, host korban dan penyerang.

kita bisa memanfaatkan filter opcode:
- opcode == 1 berfungsi memperlihatkan semua jenis ARP Request
- opcode == 2 berfungsi memperlihatkan semua jenis ARP Reply

Langkah awal, kita dapat meneliti Request yang dikirim menggunakan filter berikut.
```
arp.opcode == 1
```
<img width="1762" height="429" alt="image" src="https://github.com/user-attachments/assets/fd2eb43a-4a55-4c0d-9146-bc795395b996" />

disini kita mendapat melihat ada peringatan yaitu Duplicate use of 192.168.1.4 detected. untuk penjelasan yang ada kotak putih kita dapat melihat bahwa ip tersebut dipetakan ke 2 alamat MAC yang berbeda.

### Mengidentifikasi Alamat IP ASLI
untuk mengidentifikasi alamat asli dari host adalah apa alamat IP awal dari perangkat tersebut. jika kita mengetahuinya ini dapat membantu kita menentukan perangkat mana yang mengubah alamat IP nya melalui pemalsuan MAC.

kita akan mencari tau informasinya dalam ARP Request menggunakan filter ini
```
(arp.opcode) && ((eth.src == 08:00:27:53:0c:ba) || (eth.dst == 08:00:27:53:0c:ba))
```
<img width="1760" height="670" alt="image" src="https://github.com/user-attachments/assets/a2693e8f-3d21-4533-b61c-57246c7febf4" />

setelah ditelusuri ternyata IP dari Mac 08:00:27:53:0c:ba adalah 192.168.10.5 dan setelah itu berubah menjadi 192.168.10.4 MAC ini menyamar ke host lain dan mengatakan bahwa dirinya adalah 192.168.1.4. bukti ini jelas ada upaya ARP Spoofing atau cache poisoning

sekarang kita periksa Network Traffic dari Mac mencurigakan ini menggunakan filter berikut:
```
eth.addr == 50:eb:f6:ec:0e:7f or eth.addr == 08:00:27:53:0c:ba
```
<img width="1795" height="577" alt="image" src="https://github.com/user-attachments/assets/f1ffb69c-4b0e-46bc-b6c5-21193eddc324" />

bisa dilihat gambar diatas korban kesulitan untuk terhubung ke internet karena penyerang sedang melakukan DOS attack, penyerang tidak meneruskan paket internet korban, dan jika penyerang meneruskan paket internet korban artinya penyerang hanya sedang melakukan MITM attack .
