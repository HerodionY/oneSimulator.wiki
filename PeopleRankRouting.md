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



English : 

Description of PeopleRankRouting Code
PeopleRankRouting is a class that implements the PeopleRank-based routing algorithm within a distributed network context, such as Mobile Ad Hoc Networks (MANETs) or Delay Tolerant Networks (DTNs). The routing process here is based on the PeopleRank, or social rank, of a node (host) within the network. The algorithm directs messages to nodes with higher PeopleRank, considered more important or more connected in the network.

Here is an explanation of the code section by section for the PeopleRankRouting class:

1. Variable Declarations and Initialization
dumpingFactor: The damping factor used to control the influence of friends on PeopleRank.
treshold: The threshold for the duration of a connection that needs to be considered for calculating PeopleRank.
peopleRankUpdate: A map storing the PeopleRank updates for each host, with a tuple containing the rank and the number of friends.
connectionHistory: Stores the history of connection durations between hosts.
startTimeStamps: Stores the start time of each connection for calculating the duration.
hosts: A set that stores the connected hosts (friends) within the network.
2. Constructor
PeopleRankRouting(Settings s): This constructor initializes the object with configuration parameters (such as dumpingFactor and treshold) and sets up the necessary data structures (like connectionHistory, peopleRankUpdate, and hosts).

PeopleRankRouting(PeopleRankRouting pr): A copy constructor that creates a copy of an existing PeopleRankRouting object.

3. Methods connectionUp and doExchangeForNewConnection
connectionUp(DTNHost thisHost, DTNHost peer): Handles the establishment of a new connection, although no further implementation is provided in the code.
doExchangeForNewConnection(Connection con, DTNHost peer): Calculates and updates the start time of the connection for both hosts (thisHost and peer) when a new connection is established.
4. Method connectionDown
connectionDown(DTNHost thisHost, DTNHost peer): This method is called when the connection between two hosts is broken. It logs the duration of the connection and updates the connectionHistory. If the duration exceeds the threshold, the peer is added to the friend list (hosts), and PeopleRank is recalculated.
5. Helper Methods
getPreviousConnectionStartTime(DTNHost thisHost, DTNHost peer): Retrieves the start time of the last connection between two hosts for calculating the duration.
getOtherDecisionEngine(DTNHost h): Retrieves the routing decision engine from another connected host (peer).
6. Routing Methods
isFinalDest(Message m, DTNHost aHost): Checks if the message has reached its final destination.
newMessage(Message m): Detects new messages.
shouldDeleteOldMessage(Message m, DTNHost hostReportingOld): Decides whether old messages should be deleted.
shouldDeleteSentMessage(Message m, DTNHost otherHost): Decides whether sent messages should be deleted.
shouldSaveReceivedMessage(Message m, DTNHost thisHost): Decides whether received messages should be saved.
shouldSendMessageToHost(Message m, DTNHost otherHost, DTNHost thisHost): The main function to determine whether a message should be sent to another host based on PeopleRank. It uses PeopleRank to decide if the destination host has a higher rank than the sending host.
7. PeopleRank Calculation
calculatePeopleRank(DTNHost host): This method calculates the PeopleRank for a specific host using the formula:
​
![image](https://github.com/user-attachments/assets/22eab626-3fe3-43e1-989d-bef10b0d84cd)
 

where d is the damping factor, PeR(N_j) is the PeopleRank of the friend, and |F(N_j)| is the number of friends of node N_j. This function computes PeopleRank based on the contributions from each friend that is connected.

8. Replication and Update Methods
replicate(): Creates a copy of the PeopleRankRouting object for replication purposes.
update(DTNHost thisHost): Used to update the status of a specific host (though no specific implementation is provided in this code).

9. Retrieve All Rankings
getAllRankings(): Returns a map containing the PeopleRank of each host in the network.

10. Get Total Friends
getTotalFriends(DTNHost host): Returns the number of friends a particular host has, based on the data stored in peopleRankUpdate.


Summary:
PeopleRankRouting is an implementation of a PeopleRank-based algorithm for routing messages within a network. The algorithm approaches the routing problem by considering the "influence" or "importance" of nodes in the network, sending messages through nodes with higher PeopleRank, which are considered more central or more connected in the network. The class also provides mechanisms for updating connection status, recalculating PeopleRank after connections are broken, and making routing decisions based on ranking.

The data structures used allow message processing based on social relationships, utilizing factors such as connection time and duration as a way to determine the strength of relationships between nodes.