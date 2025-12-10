# Project Progress 4: Workflow RAG (Ingest Data)

**Fokus:** Membangun pipeline otomatisasi untuk membaca dokumen dari Google Drive, mengubahnya menjadi vektor (embedding), dan menyimpannya ke database Pinecone.

## 📋 Deskripsi Singkat
Pada progress ini, sistem dirancang untuk memproses "Knowledge Base" bagi AI. Dokumen PDF yang diupload ke folder khusus di Google Drive akan secara otomatis dideteksi, diunduh, dipecah menjadi bagian-bagian kecil (chunking), dikonversi menjadi angka vektor, dan disimpan ke Pinecone Vector Database.

## 🛠️ Modifikasi Teknis (Penting)
Dikarenakan keterbatasan kuota pada OpenAI API, workflow ini dimodifikasi menggunakan **Google Gemini API** yang lebih efisien (Free Tier).

Berikut adalah spesifikasi teknis perubahan tersebut:
* **Provider Embedding:** Google Gemini (PaLM)
* **Model:** `models/text-embedding-004`
* **Dimensi Vektor:** **768** (Berbeda dengan OpenAI yang 1536)
* **Pinecone Index:** Dikonfigurasi ulang menggunakan metric `Cosine` dan dimensi `768`.

## ⚙️ Komponen Workflow n8n
Workflow ini terdiri dari node-node berikut:

1.  **Google Drive Trigger:**
    * Event: `File Created`
    * Fungsi: Memantau folder project dan memicu workflow saat ada file PDF baru.
2.  **Google Drive (Download):**
    * Fungsi: Mengunduh file binary fisik dari Google Drive.
3.  **Default Data Loader:**
    * Fungsi: Membaca data binary agar siap diproses.
4.  **Recursive Character Text Splitter:**
    * Config: `Chunk Size: 1000`, `Overlap: 100`
    * Fungsi: Memecah teks panjang agar muat dalam context window model.
5.  **Google PaLM Embeddings:**
    * Fungsi: Mengubah teks chunks menjadi vektor (768 dimensi).
6.  **Pinecone Vector Store:**
    * Operation: `Upsert`
    * Fungsi: Menyimpan vektor beserta metadata (teks asli) ke database.

## 📸 Lampiran Bukti

### 1. Tampilan Workflow n8n (Sukses)
Berikut adalah tangkapan layar workflow yang telah dieksekusi dan berjalan lancar (hijau):

![Screenshot Workflow n8n](screenshot-n8n.png)

### 2. Dashboard Pinecone
Bukti bahwa data vektor berhasil masuk ke index `rag-gemini-fix`:

![Screenshot Pinecone](screenshot-pinecone.png)

---
**Catatan:**
File workflow `.json` disertakan dalam folder ini dengan nama `workflow-rag-google-drive.json`.
