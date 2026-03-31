# GenAI Simulation - Simulasi & Animasi AI Interaktif

Aplikasi web edukatif yang menjelaskan konsep AI dari fondasi matematika hingga Large Language Model (LLM) secara visual dan interaktif menggunakan animasi Canvas HTML5.

**Demo:** Deploy di Vercel sebagai static site.

## Fitur

- **13 Chapter Interaktif** - Materi terstruktur dari dasar hingga advanced
- **Animasi Canvas Real-time** - Visualisasi interaktif 60fps tanpa library eksternal
- **100% Client-side** - Tidak memerlukan backend, semua berjalan di browser
- **Responsive Design** - Mendukung desktop dan mobile
- **Referensi Akademik** - Setiap materi dilengkapi sitasi paper dan buku

## Daftar Materi

| # | Topik | File | Deskripsi |
|---|-------|------|-----------|
| 1 | Data & Machine Learning | `1-data-ml.html` | Apa itu data, dataset, definisi ML (Tom Mitchell, 1997), konsep model |
| 2 | Persamaan Garis Lurus | `2-linear-equation.html` | y = mx + b, simple linear regression, OLS, koneksi ke neuron |
| 3 | Regresi Linear Multivariat | `3-multivariate-regression.html` | Multiple features, notasi matriks, MSE cost function |
| 4 | Regresi Logistik | `4-logistic-regression.html` | Sigmoid, decision boundary, binary cross-entropy loss |
| 5 | Gradient Descent | `5-gradient-descent.html` | Optimasi, learning rate, Batch/SGD/Mini-batch |
| 6 | Preprocessing Data | `6-preprocessing.html` | Missing values, normalization, encoding, train/test split |
| 7 | Neural Network Dasar | `7-neural-network.html` | Perceptron, forward pass, backpropagation, activation functions |
| 8 | Recurrent Neural Network | `8-rnn.html` | Hidden state, LSTM, Seq2Seq |
| 9 | Autoencoder | `9-autoencoder.html` | Encoding-decoding, latent space, word embeddings |
| 10 | Transformer | `10-transformer.html` | Self-attention, Q/K/V, multi-head attention, positional encoding |
| 11 | BERT | `11-bert.html` | Bidirectional encoder, masked language model, fine-tuning |
| 12 | GPT | `12-gpt.html` | Autoregressive decoder, causal masking, text generation |
| 13 | LLM Pipeline | `13-llm-pipeline.html` | Pre-training, fine-tuning, RLHF, deployment |

## Tech Stack

- **HTML5** - Struktur semantik
- **CSS3** - Styling modern (gradients, flexbox, grid, backdrop-filter)
- **Vanilla JavaScript (ES6+)** - Tanpa framework atau library eksternal
- **HTML5 Canvas 2D API** - Semua visualisasi dan animasi
- **Vercel** - Deployment sebagai static site

## Cara Menjalankan

### Lokal (tanpa server)

Cukup buka file `index.html` di browser:

```bash
# Clone repository
git clone git@github.com:situkangsayur/genai-simulation.git
cd genai-simulation

# Buka di browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Lokal dengan HTTP Server

```bash
# Menggunakan Python
python3 -m http.server 8000

# Atau menggunakan Node.js (npx)
npx serve .

# Lalu buka http://localhost:8000
```

### Deploy ke Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Atau deploy via GitHub:
# 1. Push ke repository GitHub
# 2. Import project di vercel.com
# 3. Framework Preset: "Other"
# 4. Build Command: (kosongkan)
# 5. Output Directory: ./
# 6. Deploy!
```

Konfigurasi Vercel sudah tersedia di `vercel.json`.

## Struktur Project

```
genai-simulation/
├── index.html                        # Landing page dengan roadmap
├── 1-data-ml.html                    # Chapter 1: Data & ML
├── 2-linear-equation.html            # Chapter 2: Persamaan Garis Lurus
├── 3-multivariate-regression.html    # Chapter 3: Regresi Multivariat
├── 4-logistic-regression.html        # Chapter 4: Regresi Logistik
├── 5-gradient-descent.html           # Chapter 5: Gradient Descent
├── 6-preprocessing.html              # Chapter 6: Preprocessing
├── 7-neural-network.html             # Chapter 7: Neural Network
├── 8-rnn.html                        # Chapter 8: RNN & LSTM
├── 9-autoencoder.html                # Chapter 9: Autoencoder
├── 10-transformer.html               # Chapter 10: Transformer
├── 11-bert.html                      # Chapter 11: BERT
├── 12-gpt.html                       # Chapter 12: GPT
├── 13-llm-pipeline.html              # Chapter 13: LLM Pipeline
├── references.html                   # Daftar referensi lengkap
├── vercel.json                       # Konfigurasi deployment Vercel
├── .gitignore                        # Git ignore rules
└── README.md                         # Dokumentasi ini
```

## Referensi Utama

- Mitchell, T. M. (1997). *Machine Learning*. McGraw-Hill.
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*. MIT Press. [deeplearningbook.org](https://www.deeplearningbook.org/)
- Vaswani, A. et al. (2017). "Attention Is All You Need." *NeurIPS*.
- Devlin, J. et al. (2019). "BERT: Pre-training of Deep Bidirectional Transformers." *NAACL-HLT*.
- Radford, A. et al. (2018-2020). GPT Series. OpenAI.

Daftar referensi lengkap tersedia di halaman [Referensi](references.html).

## Lisensi

Dibuat untuk keperluan pendidikan di Tazkia University College of Islamic Economics, 2026.
