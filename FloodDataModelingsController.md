# public function index()
### parameter input
N/A
### output
index.blade.php
### url
/flood-data-modelings
### deskripsi
Digunakan untuk menampilkan halaman awal data master Flood Data Modeling.

# public function create()
### parameter input
N/A
### output
create.blade.php / create Database
### deskripsi
Digunakan untuk menampilkan halaman create data master Flood Data Modeling.

# public function store(Request $request)
### parameter input
$request : Request
### output
create.blade.php
### deskripsi
Digunakan untuk membuat data "Flood Data Modeling" + Validasi.

#  public function show($id)
### parameter input
$id
### output
show.blade.php
### deskripsi
Digunakan untuk menampilkan data berdasarkan Id yang di pilih.

# public function edit($id)
### parameter input
$id
### output
edit.blade.php
### deskripsi
Digunakan untuk menampilkan halaman edit data berdasarkan Id yang di pilih.

# public function update(Request $request, $id)
### parameter input
$request : Request
$id
### output
edit.blade.php / edit Database
### deskripsi
Digunakan untuk meng-update / edit data berasarkan Id yang di pilih.

# public function destroy($id)
### parameter input
$id
### output
N/A
### deskripsi
Digunakan untuk meng-hapus data berdasarkan Id yang di pilih.

# private function handleUpload(Request $request, $flooddatamodeling)
### parameter input
$request : Request
$flooddatamodeling
### output
N\A
### deskripsi
Digunakan untuk meng-upload file ketika membuat data baru "Flood Data Modeling"