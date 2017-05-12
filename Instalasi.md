1. Install postgresql
2. Install Composer
3. Clone Git
   "git@github.com:budiaji/flood-data-viewer.git"
4. Buka Postgresql lalu buat database nya
5. Download file sql di
   https://drive.google.com/drive/folders/0B_MdiqzcD7AfM09nMm1UN0lqdEU?usp=sharing
6. Pindahkan file Sql yang sudah di download ke dalam folder
   "C:\xampp\pgsql\bin"
7. Buka Command Prompt >>> Pastikan path berada di dalam
  - "C:\xampp\pgsql\bin"
  - Eksport file sql yang sudah di download tadi dengan memasukan perintah
  - psql -U nama_user -d nama_database -f nama_file_sql.sql
   Sebagai Contoh :
   psql -U admin -d flood_viewer -f fv.sql
8. Buat file .env atau copy paste file .env.example menjadi .env
9. Buat file database.php yang berada di dalam folder config atau copy paste file setup config/database.php. backup
   menjadi database.php
10. run "composer update" in terminal / Command Prompt
11. run "php artisan larasset:serve"
12. run "php artisan serve"
13. Buka Browser lalu ketik di url localhost:8000