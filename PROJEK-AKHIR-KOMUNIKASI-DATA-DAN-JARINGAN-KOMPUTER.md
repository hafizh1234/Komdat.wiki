# APLIKASI TEEWORDLS
---
## Anggota Kelompok
### Fakhoor Izaaz Wildanrahman (G64170017)
### Hafizh Haritsa (G64170045)
### Rizky Abdullah Falah (G64170063)
### Rafie Fadlurahman (G64170074)
---
## Sekilas Tentang
---
#### **Teeworlds** adalah salah satu aplikasi web games multiplayer online gratis (Open source 2D retro) yang tersedia untuk semua sistem operasi utama. Baik sistem operasi Windows 32 bit, Windows 64 bit, Linux x86, Linux x86_64, dan Mac OS X. Gambaran dari aplikasi web game ini menceritakan pertarungan antara pemain utama dengan 16 pemain lainnya dalam berbagai mode permainan, termasuk mode permainan **Team Deathmatch** dan **Capture The Flag**. 
---
## Instalasi
1. Mendownload *Virtual Private Server* terlebih dahulu 
   Gunanya adalah memberikan kebebasan untuk client dalam menginstal aplikasi server apa saja dan dapat menjalankan segala aplikasi yang memakai server tersebut. Hal ini, memudahkan kita dalam menginstal aplikasi Teeworlds dengan aplikasi serever yang diberikan oleh Teeworlds. Oleh karena IPB telah menyediakan VPS yang gratis, maka kita akan memakai VPS yang telah disediakan oleh IPB untuk menginstal game Teeworlds. Dengan menggunakan *vdi* yang telah tersedia di http://repo.apps.cs.ipb.ac.id/lab/ubuntu-server.vdi.gz, maka kita dapat menggunakan server Ubuntu 18.04 menggunakan Virtual Machine (VM).

2. Menyeting port-forwarding untuk host agar dapat mengakses VM yang telah kita buat
   Menyetel port-forwarding yang tersedia di *"Settings->Network->Advanced->Port Forwarding"* menjadi:
   SS

  Setelah menyeting port forwarding dengan format di atas, maka kita akan memulai virtual box dengan headless start.  

3. Menyetel LINUX Apache MYSQL and PHP
   ># akses vm dari host
    ssh student@localhost -p 2200

    # set repo
    sudo tee /etc/apt/sources.list << !
    deb http://repo.apps.cs.ipb.ac.id/ubuntu bionic          main restricted universe multiverse
    deb http://repo.apps.cs.ipb.ac.id/ubuntu bionic-updates  main restricted universe multiverse
    deb http://repo.apps.cs.ipb.ac.id/ubuntu bionic-security main restricted universe multiverse
    !

    # instal apache, mysql, php
    sudo apt update
    sudo apt install apache2 php mysql-server
    sudo apt install php-mysql php-gd php-mbstring php-xml php-curl
    sudo service apache2 restart

lalu untuk mengecek apakah kita sudah menginstall Apache atau belum ada di http://localhost:8000.

4. Menginstall aplikasi Teeworld Server
   >sudo apt-get install teeworlds
   >sudo apt 