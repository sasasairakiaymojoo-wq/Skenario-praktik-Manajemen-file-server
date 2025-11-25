# Skenario_praktik_manajemen_file_server

# tugas_so_saira
# LAPORAN PRATIKUM
## Nama: Sasa Saira Kiay Mojo
## NIM: 05301425015
## MK : Sistem Operasi (project 2)
## Kelas : Sistem Informasi -A

### (pt.1) Script Membuat Struktur Proyek
https://drive.google.com/file/d/1l3egHEY70rP1xGVzwGOrSEDEEeZUVGUH/view?usp=drivesdk

#### 1.Buat struktur direktori.
mkdir -p server/marketing/document server/marketing/archives
mkdir -p server/engineerin/document server/engineering/archives
mkdir -p server/hr/document server/hr/archives
#### 2. pindahkan dan salin file.
mv report1.pdf server/marketing/documents
mv data2.xlsx server/engineering/documents
cp server/marketing/documents report1.pdf server/marketing/archives
cp server/engineering/documents data2.xlsx server/engineering/archives

### (pt.2) Script Membuat Struktur Proyek
https://drive.google.com/file/d/1ik8fL8qi8_a8oZa9EKfFwrfDcmd0Z6kC/view?usp=drivesdk

#### 3. atur permission 
sudo groupadd marketing 
sudo groupadd engineering
sudo groupadd hr
#### 4. cari dan filter file
find server -name "*.pdf"
find server -name "*.pdf" -mtime -7
find server -name "*.pdf" -mtime -7 > pdf_minggu_lalu.txt
