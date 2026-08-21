<div id="top">
<h1 align="center">⚡ Smart Home Energy Management — AI-Powered Backend</h1>
<p align="center">
  <em>Backend service berbasis Go yang mengintegrasikan model AI dari Hugging Face untuk menganalisis konsumsi energi rumah tangga dan memberikan rekomendasi penghematan melalui chat.</em>
</p>

<p align="center">
  <a href="https://github.com/Huntbase/Project-Ahkir-RG">
    <img src="https://img.shields.io/github/repo-size/Huntbase/Project-Ahkir-RG?label=Repo%20Size&color=green&logo=github" alt="Repo Size">
  </a>
  <a href="https://github.com/Huntbase/Project-Ahkir-RG/commits/main">
    <img src="https://img.shields.io/github/last-commit/Huntbase/Project-Ahkir-RG?label=Last%20Commit&color=blueviolet&logo=git" alt="Last Commit">
  </a>
  <br />
  <img src="https://img.shields.io/badge/Go-backend-00ADD8?logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/HuggingFace-Inference%20API-FFD21E?logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/React-example%20frontend-61DAFB?logo=react&logoColor=black" alt="React">
</p>
</div>

🔗 **Live Demo:** _[belum di-deploy — dalam proses]_
📦 **Repo:** [github.com/Huntbase/Project-Ahkir-RG](https://github.com/Huntbase/Project-Ahkir-RG)

> **Catatan tentang tech stack:** Logic inti aplikasi ini — pemrosesan data, integrasi AI, dan seluruh business logic — ditulis dalam **Go**. Repo ini juga menyertakan contoh frontend React (disediakan sebagai bagian dari spesifikasi tugas), yang menyebabkan GitHub mendeteksi bahasa dominan repo sebagai JavaScript meski backend sepenuhnya Go.

> **Catatan tentang scope:** Proyek ini dikerjakan berdasarkan spesifikasi test-driven dengan skeleton project yang disediakan (struktur `main.go`, `model.go`, `fileRepository.go`, dan definisi endpoint). Implementasi logic inti — pemrosesan file, integrasi API AI, dan penanganan error — dikerjakan sepenuhnya oleh saya dan lolos seluruh test case yang ditentukan.

---

## Cara Kerja

1. User mengunggah file CSV berisi data historis konsumsi energi rumah (per perangkat, ruangan, waktu, status)
2. Sistem memproses data menjadi struktur tabular dan mengirimkannya ke model **Tapas** (`tapas-base-finetuned-wtq`) via Hugging Face Inference API untuk mengidentifikasi perangkat dengan konsumsi energi tertinggi dan terendah
3. User dapat berkonsultasi lebih lanjut melalui chat — pertanyaan diteruskan ke model **Phi-3.5-mini-instruct** untuk memberikan rekomendasi penghematan energi berbasis konteks data yang sudah diproses

---

## ✨ Fitur

- **Endpoint `/upload`** — menerima file CSV, memvalidasi struktur data, dan menghasilkan analisis konsumsi energi
- **Endpoint `/chat`** — chatbot interaktif untuk konsultasi penghematan energi berbasis data yang sudah diunggah
- **Validasi Input** — penanganan error untuk file kosong, header tidak lengkap, dan data tidak valid
- **Error Handling** — penanganan kegagalan koneksi/response dari Hugging Face API

---

## 🔧 Teknologi yang Digunakan

- **Backend:** Go (Golang)
- **AI Models:** Hugging Face Inference API — `tapas-base-finetuned-wtq` (table question-answering), `microsoft/Phi-3.5-mini-instruct` (rekomendasi berbasis chat)
- **Format Data:** CSV

---

## 🚀 Cara Menjalankan Lokal

```bash
git clone https://github.com/Huntbase/Project-Ahkir-RG.git
cd Project-Ahkir-RG
# tambahkan Hugging Face Token ke file .env
go mod tidy
go run main.go
```

Frontend contoh tersedia di folder `frontend/`:
```bash
cd frontend
npm install
npm start
```

---

<p align="center"><em>Dibuat oleh Benediktus Mikael Auwdinata</em></p>
