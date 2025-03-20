Deskripsi Kode PeopleRankRouting
PeopleRankRouting adalah kelas yang mengimplementasikan algoritma routing berbasis PeopleRank dalam konteks jaringan terdistribusi, seperti Mobile Ad Hoc Networks (MANETs) atau Delay Tolerant Networks (DTNs). Routing di sini dilakukan dengan mempertimbangkan peringkat sosial atau PeopleRank dari node (host) dalam jaringan. Algoritma ini mengarahkan pesan ke node yang memiliki PeopleRank lebih tinggi, yang dianggap lebih penting atau lebih terhubung dalam jaringan.

Berikut adalah penjelasan bagian per bagian dari kode PeopleRankRouting:

1. Deklarasi dan Inisialisasi Variabel
dumpingFactor: Faktor peluruhan yang digunakan untuk mengontrol seberapa besar pengaruh teman-teman pada PeopleRank.
treshold: Ambang batas durasi koneksi yang perlu dipertimbangkan untuk menghitung PeopleRank.
peopleRankUpdate: Map yang menyimpan pembaruan PeopleRank untuk setiap host, dengan nilai Tuple yang berisi peringkat dan jumlah teman.
connectionHistory: Menyimpan riwayat durasi koneksi antar host.
startTimeStamps: Menyimpan waktu mulai setiap koneksi untuk perhitungan durasi.
hosts: Set yang menyimpan host yang terhubung (teman) dalam jaringan.
2. Konstruktor
PeopleRankRouting(Settings s): Konstruktor ini menginisialisasi objek dengan parameter dari konfigurasi (seperti dumpingFactor dan treshold) dan menyiapkan struktur data yang diperlukan (seperti connectionHistory, peopleRankUpdate, dan hosts).

PeopleRankRouting(PeopleRankRouting pr): Konstruktor salinan yang membuat salinan dari objek PeopleRankRouting yang ada.

3. Metode connectionUp dan doExchangeForNewConnection
connectionUp(DTNHost thisHost, DTNHost peer): Menangani koneksi yang baru terhubung, meskipun dalam kode ini tidak ada implementasi lebih lanjut.
doExchangeForNewConnection(Connection con, DTNHost peer): Menghitung dan memperbarui waktu mulai koneksi untuk kedua host (thisHost dan peer) ketika sebuah koneksi baru terjalin.
4. Metode connectionDown
connectionDown(DTNHost thisHost, DTNHost peer): Dipanggil ketika koneksi antar dua host terputus. Metode ini mencatat durasi koneksi dan meng-update connectionHistory. Jika durasi koneksi lebih besar dari threshold, maka peer ditambahkan ke daftar teman (hosts) dan PeopleRank dihitung ulang.
5. Metode Pembantu
getPreviousConnectionStartTime(DTNHost thisHost, DTNHost peer): Mengambil waktu mulai koneksi terakhir antara dua host untuk menghitung durasi.
getOtherDecisionEngine(DTNHost h): Mengambil engine keputusan routing dari host lain yang terhubung (peer).
6. Metode Routing
isFinalDest(Message m, DTNHost aHost): Mengecek apakah pesan sudah mencapai tujuan akhirnya.
newMessage(Message m): Digunakan untuk mendeteksi pesan baru.
shouldDeleteOldMessage(Message m, DTNHost hostReportingOld): Memutuskan apakah pesan lama harus dihapus.
shouldDeleteSentMessage(Message m, DTNHost otherHost): Memutuskan apakah pesan yang sudah dikirim harus dihapus.
shouldSaveReceivedMessage(Message m, DTNHost thisHost): Memutuskan apakah pesan yang diterima harus disimpan.
shouldSendMessageToHost(Message m, DTNHost otherHost, DTNHost thisHost): Fungsi utama untuk menentukan apakah pesan harus dikirim ke host lain berdasarkan PeopleRank. Menggunakan PeopleRank untuk memutuskan apakah host tujuan memiliki peringkat lebih tinggi dari host pengirim.
7. Perhitungan PeopleRank
calculatePeopleRank(DTNHost host): Menghitung nilai PeopleRank untuk host tertentu menggunakan rumus:
![image](https://github.com/user-attachments/assets/c420f904-3dae-4a20-886e-aff096e28a94)
PeR(Ni)=(1−d)+d×∑∣F(Nj)∣PeR(Nj )
​
Di mana d adalah damping factor, PeR(N_j) adalah PeopleRank dari teman, dan |F(N_j)| adalah jumlah teman dari node N_j. Fungsi ini menghitung PeopleRank berdasarkan kontribusi dari setiap teman yang terhubung.
8. Metode Replikasi dan Pembaruan
replicate(): Membuat salinan dari objek PeopleRankRouting untuk replikasi.
update(DTNHost thisHost): Digunakan untuk memperbarui status dari host tertentu (meskipun dalam kode ini belum ada implementasi spesifik).
9. Mengambil Semua Peringkat
getAllRankings(): Mengembalikan map yang berisi semua peringkat (PeopleRank) dari setiap host dalam jaringan.
10. Mengambil Total Teman
getTotalFriends(DTNHost host): Mengembalikan jumlah teman yang dimiliki oleh host tertentu, berdasarkan data yang disimpan dalam peopleRankUpdate.