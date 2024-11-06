Untuk membuat dan mengompilasi paket **luci-app-openclash** sendiri di OpenWrt, berikut adalah langkah-langkah yang lebih mendetail untuk membangunnya dari sumber. Proses ini melibatkan pengaturan SDK OpenWrt, mengunduh kode sumber OpenClash, dan akhirnya mengompilasi paketnya.

### **Langkah 1: Siapkan SDK OpenWrt**
SDK (Software Development Kit) OpenWrt memungkinkan Anda untuk mengompilasi paket secara lokal. Anda akan membutuhkan SDK yang sesuai dengan versi OpenWrt yang digunakan di router Anda.

1. **Unduh SDK OpenWrt**:
   - Sesuaikan versi SDK dengan versi OpenWrt yang Anda gunakan. Misalnya, jika Anda menggunakan **OpenWrt 22.03.6**, Anda bisa mengunduh SDK dari halaman [OpenWrt Archive](https://archive.openwrt.org/).
   - Gunakan perintah `curl` atau browser untuk mengunduhnya ke direktori `/tmp` atau lokasi yang diinginkan:
     ```bash
     curl -SLk --connect-timeout 30 --retry 2 "https://archive.openwrt.org/releases/22.03.6/packages/x86_64/base/OpenWrt-SDK-22.03.6-x86_64_gcc-10.3.0_uClibc-1.0.2_Linux-x86_64.tar.bz2" -o "/tmp/SDK.tar.bz2"
     ```

2. **Ekstrak SDK**:
   Setelah unduhan selesai, ekstrak SDK di direktori `/tmp` atau lokasi yang Anda pilih:
   ```bash
   cd /tmp
   tar xjf SDK.tar.bz2
   cd OpenWrt-SDK-22.03.6-*
   ```

### **Langkah 2: Persiapkan Proyek `luci-app-openclash`**
Setelah SDK siap, kita akan menyiapkan proyek untuk OpenClash di dalam SDK OpenWrt.

1. **Clone Repositori OpenClash**:
   Di dalam SDK, buat direktori untuk **OpenClash** dan clone repositori **OpenClash** dari GitHub:
   ```bash
   mkdir -p package/luci-app-openclash
   cd package/luci-app-openclash
   git init
   git remote add -f origin https://github.com/vernesong/OpenClash.git
   git config core.sparsecheckout true
   echo "luci-app-openclash" >> .git/info/sparse-checkout
   git pull --depth 1 origin master
   git branch --set-upstream-to=origin/master master
   ```

2. **Pastikan Semua Submodul Git Terunduh**:
   Jika ada submodul Git, pastikan untuk mengunduhnya dengan perintah:
   ```bash
   git submodule update --init --recursive
   ```

### **Langkah 3: Kompilasi OpenClash**
Sekarang kita siap untuk mengompilasi paket **luci-app-openclash** di OpenWrt.

1. **Persiapkan Pengaturan Build**:
   Kembali ke direktori utama SDK dan pastikan file konfigurasi sudah ada.
   ```bash
   cd ../..
   make menuconfig
   ```
   Pilih opsi untuk **LuCI** -> **Applications** -> **luci-app-openclash** dalam menu konfigurasi. Pastikan paket ini dipilih untuk dibangun.

2. **Kompilasi Paket**:
   Setelah konfigurasi selesai, mulailah kompilasi dengan perintah berikut:
   ```bash
   make package/luci-app-openclash/compile V=99
   ```

3. **Tempatkan File IPK**:
   Setelah proses kompilasi selesai, file **IPK** yang telah dibangun akan berada di:
   ```bash
   ./bin/ar71xx/packages/base/luci-app-openclash_*-beta_all.ipk
   ```

### **Langkah 4: Instalasi Paket di OpenWrt**
Setelah Anda mendapatkan file **IPK**, langkah selanjutnya adalah menginstalnya di OpenWrt.

1. **Transfer File IPK ke OpenWrt**:
   Anda bisa mentransfer file **IPK** menggunakan SCP atau cara lain yang Anda pilih. Misalnya:
   ```bash
   scp luci-app-openclash_*.ipk root@192.168.1.1:/tmp/
   ```

2. **Instal Paket di OpenWrt**:
   Setelah file IPK berhasil ditransfer, instal menggunakan `opkg`:
   ```bash
   opkg install /tmp/luci-app-openclash_*.ipk
   ```

### **Langkah 5: Konfigurasi OpenClash**
1. **Akses Antarmuka Web LuCI**:
   Setelah instalasi selesai, buka browser dan akses **OpenWrt LuCI** di alamat IP router Anda (misalnya, `http://192.168.1.1/`).

2. **Masuk ke Konfigurasi OpenClash**:
   Setelah itu, pergi ke **Services** -> **OpenClash** di menu LuCI untuk mengonfigurasi OpenClash sesuai kebutuhan Anda (seperti menambahkan file konfigurasi Clash, memilih server proxy, dll).

### **Catatan Penting**:
- **Paket yang Diperlukan**: Jika Anda menemui kesalahan atau ketergantungan yang hilang, pastikan untuk menginstal semua paket yang diperlukan seperti `bash`, `curl`, `dnsmasq`, dll, sesuai dengan daftar ketergantungan yang disebutkan sebelumnya.
- **SDK dan OpenClash Compatibility**: Pastikan Anda menggunakan versi SDK yang sesuai dengan router Anda dan kompatibel dengan versi OpenClash yang Anda inginkan.
  
Dengan mengikuti langkah-langkah di atas, Anda akan dapat mengompilasi dan menginstal **luci-app-openclash** sendiri di OpenWrt.


***

***

***
### v0.46.033-beta Pre-release - OpenClash

**Dikeluarkan oleh:** @vernesong  
**Tanggal Rilis:** 23 September 2024  
**Versi:** v0.46.033-beta  
**Commit:** fc741a8  
**Waktu Rilis:** 2024-09-24 00:20 GMT+0800

---

### **Instalasi Dependencies**

Sebelum menginstal OpenClash, pastikan untuk menginstal dependencies berikut:

#### **remove dnsmasq dan install dnsmasq-full**
```
opkg update

opkg install dnsmasq-full --download-only && opkg remove dnsmasq && opkg install dnsmasq-full --cache . && rm *.ipk
```

#### **iptables:**

```bash
opkg update
opkg install coreutils-nohup bash iptables dnsmasq-full curl ca-certificates ipset ip-full iptables-mod-tproxy iptables-mod-extra libcap libcap-bin ruby ruby-yaml kmod-tun kmod-inet-diag unzip luci-compat luci luci-base
```

#### **nftables:**

```bash
opkg update
opkg install coreutils-nohup bash dnsmasq-full curl ca-certificates ipset ip-full libcap libcap-bin ruby ruby-yaml kmod-tun kmod-inet-diag unzip kmod-nft-tproxy luci-compat luci luci-base
```

#### **unduh dan install**
```
wget -O /tmp/openclash.ipk https://cdn.jsdelivr.net/gh/vernesong/OpenClash@v0.45.121-beta/luci-app-openclash_0.45.121-beta_all.ipk
opkg install /tmp/openclash.ipk
```
---

### **Panduan Pengguna (User Manual)**

1. **Verifikasi Versi Kernel yang Dikenal**:  
   Sebelum memulai, pastikan untuk memverifikasi versi kernel yang dikompilasi pada tab "Pembaruan Versi" di halaman pengaturan plugin. Anda juga dapat mengunduh core Clash secara manual, mengekstraknya ke folder `/etc/openclash/core/`, dan mengganti nama file biner menjadi `clash_meta`.

---

### **Penting untuk Diperhatikan (Important Notes)**

- **IPV6 dan Layanan Terkait**: Tidak disarankan untuk mengaktifkan IPV6 dan layanan terkait pada router Anda, karena sebagian besar masalah koneksi jaringan yang dilaporkan terkait dengan ini.
- **Masalah DNS**: Jika browser menggunakan DNS aman, hal ini dapat menyebabkan masalah pemisahan aliran. Harap nonaktifkan.
- **Modifikasi Hosts**: Beberapa perangkat lunak dapat memodifikasi file HOSTS perangkat, yang dapat menyebabkan masalah pemisahan aliran. Pastikan untuk memeriksa file HOSTS.
- **Panel Kontrol Kosong**: Jika panel kontrol menunjukkan tampilan kosong, coba untuk menyegarkan cache browser.
- **Proxy Default**: Proxy default akan mengarahkan lalu lintas lokal. Untuk unduhan BT, PT, dll., harap gunakan mode pengalihan (redir) dan hindari masalah pengalihan lalu lintas. Anda dapat mengatur alamat pengalihan ke koneksi langsung dalam aturan.

---

### **Pertanyaan Umum (FAQ)**

1. **Bagaimana cara mencadangkan dan mengembalikan pengaturan plugin?**  
   Anda dapat mencadangkan pengaturan plugin dan mengunggah file terkompresi di halaman manajemen file konfigurasi untuk mengembalikannya.

---

### **Perubahan Versi (Version Changes)**

- **Memperbaiki Masalah yang Dikenal**  
  Lihat Changelog Lengkap: v0.46.031-beta...v0.46.033-beta

---

### **Aset**

- **[luci-app-openclash_0.46.033-beta_all.ipk](https://github.com/vernesong/OpenClash/releases/download/v0.46.033-beta/luci-app-openclash_0.46.033-beta_all.ipk)**  
  Ukuran: 5.88 MB (Dikeluarkan 23 Sep)

- **Kode Sumber**  
  - [ZIP](https://github.com/vernesong/OpenClash/archive/refs/tags/v0.46.033-beta.zip)
  - [TAR.GZ](https://github.com/vernesong/OpenClash/archive/refs/tags/v0.46.033-beta.tar.gz)

---

**Reaksi:** 52 orang bereaksi



***

***
```
#!/bin/sh
opkg update

opkg install dnsmasq-full --download-only && opkg remove dnsmasq && opkg install dnsmasq-full --cache . && rm *.ipk

opkg install wget-ssl coreutils-nohup bash iptables curl ca-certificates ipset ip-full iptables-mod-tproxy iptables-mod-extra libcap libcap-bin ruby ruby-yaml kmod-tun luci-compat libcurl4

wget -O /tmp/openclash.ipk https://cdn.jsdelivr.net/gh/vernesong/OpenClash@v0.45.121-beta/luci-app-openclash_0.45.121-beta_all.ipk
opkg install /tmp/openclash.ipk
rm -f /tmp/openclash.ipk
```