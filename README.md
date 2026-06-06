# 📚 Bookshelf App — User Authentication & Intelligence

Repository ini berisi proyek **Bookshelf App** berbasis **Python Flask**, yang dikerjakan sebagai bagian dari lab [Google Cloud Skills Boost / Qwiklabs](https://www.cloudskillsboost.google/): *Developing Applications on Google Cloud*.

Proyek ini mengimplementasikan autentikasi pengguna modern dengan **Google OAuth 2.0** serta integrasi kecerdasan buatan menggunakan **Google Cloud Translation API**.

---

## ✨ Fitur Utama

| Fitur | Deskripsi |
|---|---|
| 🔐 **User Authentication** | Login aman terintegrasi dengan Google Account via OAuth 2.0 |
| ☁️ **Cloud Storage** | Penyimpanan data buku dan profil pengguna di Google Cloud |
| 🌐 **AI Translation** | Penerjemahan deskripsi buku secara otomatis dengan Google Cloud Translation API |

---

## 🛠️ Cara Kerja Aplikasi

### 1. Alur Autentikasi Pengguna

Autentikasi ditangani oleh modul `oauth.py` dan `profiledb.py` dengan alur berikut:

```
Pengguna klik "Login with Google"
        ↓
Redirect ke server login Google
        ↓
Google mengembalikan authorization code ke callback URI
        ↓
Aplikasi menukar kode → access token → profil pengguna
        ↓
Profil (Nama, Email, Foto) disimpan/dicocokkan via profiledb.py
```

### 2. Alur Penerjemahan (AI Intelligence)

Penerjemahan teks ditangani oleh modul `translate.py`:

```
Pengguna memilih bahasa target
        ↓
translate.get_languages() mengirim teks ke Cloud Translation API
        ↓
API mengembalikan teks terjemahan secara real-time
        ↓
Hasil disisipkan ke template HTML (view.html / profile.html)
```

---

## 🚀 Cara Menjalankan Secara Lokal

### Prasyarat

- Python **3.9** atau lebih baru
- Akun **Google Cloud Platform** aktif dengan Service Account Key (format JSON)
- **Google Cloud SDK** (`gcloud` CLI) terinstal

### Langkah Instalasi

**1. Clone repository**

```bash
git clone https://github.com/latif7698/bookshelf-qwiklabs.git
cd bookshelf-qwiklabs
```

**2. Buat dan aktifkan virtual environment**

```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
.\venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Konfigurasi environment variables**

```bash
# Linux / macOS
export GOOGLE_CLOUD_PROJECT="id-project-gcp-anda"
export GOOGLE_APPLICATION_CREDENTIALS="path/to/your/service-account-key.json"

# Windows (Command Prompt)
set GOOGLE_CLOUD_PROJECT=id-project-gcp-anda
set GOOGLE_APPLICATION_CREDENTIALS=path\to\your\service-account-key.json
```

**5. Jalankan aplikasi**

```bash
python main.py
```

Aplikasi akan berjalan di `http://localhost:8080` secara default.

---

## 📁 Struktur Proyek

```
bookshelf-qwiklabs/
├── main.py              # Entry point aplikasi Flask
├── oauth.py             # Logika autentikasi Google OAuth 2.0
├── profiledb.py         # Manajemen data profil pengguna
├── translate.py         # Integrasi Google Cloud Translation API
├── requirements.txt     # Daftar dependensi Python
└── templates/
    ├── view.html        # Halaman detail buku
    └── profile.html     # Halaman profil pengguna
```

---

## 🔗 Referensi

- [Google Cloud Translation API](https://cloud.google.com/translate/docs)
- [Google OAuth 2.0 Documentation](https://developers.google.com/identity/protocols/oauth2)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Google Cloud Skills Boost](https://www.cloudskillsboost.google/)