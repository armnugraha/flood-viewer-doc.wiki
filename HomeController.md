# public function index()
### parameter input
N/A
### output
index.blade.php
### url
/
### deskripsi
Digunakan untuk menampilkan halaman awal / halaman depan ketika sudah login

# public function get_districts($province_id)
### parameter input
$province_id : integer
### output
JSON String
### deskripsi
Digunakan untuk meng-collect data-data kotamadya atau kabupaten yang digunakan untuk dropdown berdasarkan provinsi

# public function filter_data(Request $request)
### parameter input
$request : Request
### output
JSON String
### deskripsi
Digunakan untuk mem-filter data ( Kabupaten, Kelurahan ) berdasarkan 

# public function search_district(Request $request)
### parameter input
$request : Request
### output
JSON String
### deskripsi
Digunakan untuk mencari wilayah berdasarkan Kabupaten dan Kelurahan, Ketika memasukan nama daerah kedalam kolom search maka marker peta akan berpindah berdasarkan nama daerah yang di tuju

# public function flood_information(Request $request)
### parameter input
$request : Request
### output
JSON String
### deskripsi
Digunakan untuk menampilkan history banjir dengan data (tahun, tinggi banjir maximum, estimasi rumah terdampak, lama rendaman) berdasarkan Nama Kabupaten atau Nama Kelurahan.

# public function cal_estimasi_loss(Request $request)
### parameter input
$request : Request
### output
JSON String
### deskripsi


# public function probability(Request $request)
### parameter input
$request : Request
### output
JSON String
### deskripsi


# public function download_excel(Request $request)
### parameter input
$request : Request
### output
Excel xlsx
### deskripsi
Digunakan untuk meng-Eksport atau men-Download data ke format Excel, yang di ambil dari Tabel Flood History dan Flood Data Modeling