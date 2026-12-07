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
<p align="center">
<img width="1596" height="736" alt="image" src="https://github.com/user-attachments/assets/cb901785-f445-4d9e-8038-2a5da429bbb1" />
</p>

```wireshark filter
arp.opcode
```
