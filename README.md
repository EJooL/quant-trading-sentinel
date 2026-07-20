# Quant Market Sentinel - AI-Powered Trading Dashboard

> Sebuah antarmuka *dashboard quantitative trading* komprehensif yang dirancang untuk menyentralisasi data pasar, meminimalisir beban kognitif, dan mempercepat pengambilan keputusan.

## Deskripsi Proyek
**Quant Market Sentinel** adalah *prototype frontend* interaktif yang dibangun sebagai bagian dari Capstone Project / Hackathon IBM SkillsBuild & Hacktiv8. Dasbor ini menyatukan visualisasi metrik *real-time* (KPI), indikator teknikal, serta analisis sentimen pasar berbasis kecerdasan buatan ke dalam satu layar kohesif dengan balutan *dark mode* profesional.

## Problem Statement
Dalam dunia *quantitative trading*, data pasar yang krusial sering kali tersebar di berbagai platform, menciptakan hambatan besar dalam pemantauan kondisi pasar secara *real-time*. Kondisi saat ini memaksa pengguna untuk berpindah-pindah antar aplikasi, menyebabkan peningkatan latensi pengambilan keputusan dan risiko kesalahan manusia akibat kelelahan kognitif (*cognitive overload*). Tanpa sistem yang menyatukan metrik teknikal dan sentimen pasar berbasis AI, momentum penting dalam mengeksekusi strategi perdagangan bisa hilang.

## Target Pengguna
Pengguna utama dari AI Agent ini mencakup *quantitative traders* yang memerlukan data akurat, *real-time*, dan terpadu untuk mengeksekusi strategi perdagangan berbasis algoritma dengan presisi tinggi. Selain itu, solusi ini juga ditujukan bagi analis keuangan yang membutuhkan visualisasi data terpusat untuk mendukung riset dan memprediksi tren pasar, serta investor ritel aktif yang membutuhkan alat bantu setingkat profesional.

## Fitur Utama
- **Simulasi Live Market Ticker:** Menggunakan Vanilla JavaScript untuk memperbarui harga aset secara acak setiap 2 detik.
- **Dynamic KPI Cards:** Menampilkan metrik krusial portofolio seperti *Daily P&L*, *Volatility Index*, dan *Max Drawdown*.
- **AI Sentiment Analysis Panel:** Visualisasi indikator *Bullish/Bearish* berbasis NLP dari agregasi berita finansial.
- **Interactive Active Trades:** Tabel algoritma *trading* yang memberikan respon visual (sorotan/ *highlight*) setiap kali data pasar diperbarui.
- **Single Page Navigation:** Logika perpindahan menu di *sidebar* yang mulus tanpa memuat ulang halaman (*reload*).

## Teknologi & Arsitektur
Proyek ini dibangun sepenuhnya menggunakan teknologi *frontend* murni tanpa *framework* eksternal untuk memastikan performa yang ringan dan modular:
- **HTML5** (Semantik dan struktur *layout*)
- **CSS3** (CSS Grid/Flexbox, *Custom Properties*, *Dark Mode Theme*)
- **Vanilla JavaScript** (Interaktivitas DOM, manipulasi data simulasi)
- **IBM Bob** (AI Coding Assistant untuk *iterative prompt engineering* dan *code generation*)

## Peluang Pengembangan Lanjutan (Future Roadmap)
- **Integrasi Backend & Database:** Menghubungkan antarmuka dengan *backend* Python dan *database* SQL untuk mengonsumsi API pasar keuangan riil (seperti Binance/Yahoo Finance) dan menyimpan riwayat *backtesting*.
- **Machine Learning Prediktif:** Membangun dan melatih model prediktif untuk memprakirakan pergerakan tren pasar jangka pendek secara otomatis.
- **Otomatisasi NLP Sentimen:** Mengganti *mock data* sentimen dengan pipeline NLP yang memproses tajuk berita (*news parsing*) secara *real-time*.
- **Chatbot Asisten Finansial:** Menyematkan asisten berbasis LLM (seperti Watsonx/Gemini) untuk *query* analisis portofolio menggunakan bahasa natural.

## Author
**Ihza Budi Cendhika**  
Mahasiswa Sistem Informasi, Universitas Negeri Surabaya (UNESA)  
*Tertarik pada Data Science, Machine Learning, & Quantitative Trading*

---
*Proyek ini dikembangkan dengan dukungan asisten AI **IBM Bob** sebagai bagian dari program **IBM SkillsBuild x Hacktiv8**.*