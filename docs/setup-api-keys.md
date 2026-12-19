# Panduan Setup API Keys & Pemilihan Model AI

Flower tidak mengunci kamu pada satu penyedia AI saja — kamu bebas memasang satu atau banyak provider sekaligus.

## Provider yang Didukung
- **Google Gemini** (`aistudio.google.com` — tersedia kuota gratis harian)
- **Groq** (`console.groq.com` — sangat cepat untuk model Llama, Qwen, DeepSeek)
- **OpenRouter** (`openrouter.ai` — akses ratusan model termasuk Claude, GPT, DeepSeek, dan model gratis)
- **Ollama / LM Studio Lokal** (tanpa API key, berjalan 100% di PC sendiri)

## Cara Memasang di Flower
1. Buka **Pengaturan → AI & Otak (Set API Keys)**.
2. Pilih provider, tempel API Key kamu, lalu tekan **Simpan & Muat Model**.
3. Flower akan mengambil daftar model asli langsung dari server provider tersebut.
4. Di **Chat Utama**, pilih model lewat pemilih model di dekat kolom ketik.
5. Di **Flower Studio**, model awal otomatis mengikuti model Chat Utama dan bisa kamu ganti khusus untuk Studio (pilihan terakhir akan selalu diingat otomatis).
