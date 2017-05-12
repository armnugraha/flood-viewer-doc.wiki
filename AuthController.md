# public function authenticated( \Illuminate\Http\Request $request, \App\User $user )
### parameter input
$request : \Illuminate\Http\Request
$user : \App\User
### output
N/A
### url
/
### deskripsi
Digunakan untuk men-set Session ketika login.

# protected function validator(array $data)
### parameter input
$data : array
### output
Validator
### deskripsi
Digunakan untuk membuat validasi agar ketika proses membuat User baru tidak akan terjadi kesalahan.

# protected function create(array $data)
### parameter input
$data : array
### output
N/A
### deskripsi
Digunakan untuk membuat User baru.

# public function logout(Request $request)
### parameter input
$request : Request
### output
N/A
### url
/login
### deskripsi
Digunakan untuk keluar dari akun / user, setelah sebelumnya melakukan login pada sebuah akun.

# public function loginPublic(\Illuminate\Http\Request $request, \App\User $user)
### parameter input
$request : \Illuminate\Http\Request
$user : \App\User
### output
N/A
### url
/
### deskripsi
Digunakan untuk membuat login otomatis beradasarkan User & Role Public.

# public function login_from_public(\Illuminate\Http\Request $request, \App\User $user)
### parameter input
$request : \Illuminate\Http\Request
$user : \App\User
### output
N/A
### url
/
### deskripsi
Digunakan untuk melakukan proses login ketika sedang berada di dalam user Public.

# public function register_from_public()
### parameter input
N/A
### output
N/A
### deskripsi
Digunakan untuk mengarahkan ke halaman url "/register" pada saat login sebagai public pada tombol "New User? Sign Up"