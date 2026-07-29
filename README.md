# 🕹️ Neon Arena - 2D Browser Game

![Game Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Game Engine](https://img.shields.io/badge/Engine-Phaser%203-blue)
![Mode](https://img.shields.io/badge/Mode-Singleplayer%20%7C%20Multiplayer-orange)
![Developer](https://img.shields.io/badge/Developer-NarevaRp-purple)

**Neon Arena** adalah game *arcade-action* 2D berbasis HTML5 dan JavaScript yang mengusung tema visual animasi neon futuristik. Game ini mendukung permainan mode tunggal melawan **Komputer (AI)** maupun mode **Berdua (Local 2 Player)** dalam satu perangkat/keyboard.

---

## 👨‍💻 Pengembang (Developer)
* **Dibuat oleh:** **NarevaRp**
* **Lisensi:** Open Source (Gratis untuk dimainkan & dikembangkan)

---

## 🌟 Fitur Utama Game

1. ⏱️ **Sistem Waktu (Timer):** Batas waktu permainan yang dinamis (30 detik). Sisa 5 detik terakhir akan memberikan notifikasi suara peringatan.
2. 📈 **Sistem Level & Progresif:** Kecepatan karakter dan AI akan bertambah di setiap kenaikan level. Setiap kali menyelesaikan level, kamu mendapatkan bonus waktu +15 detik.
3. 🔊 **Notifikasi Suara (SFX):** Suara sintetis dinamis menggunakan *Web Audio API* bawaan browser tanpa butuh file audio eksternal (suara koin, ganti mode, waktu habis, dan level up).
4. 🤖 **Musuh Versi Komputer (AI):** AI yang dirancang pintar untuk mengejar target bintang/koin terdekat.
5. 👥 **Mode 2 Player (Lokal):** Main berdua secara *real-time* bersama teman dalam satu keyboard.
6. 🎨 **Visual 2D Animasi Neon:** Efek visual kartun neon modern yang ringan, tajam, dan cepat diakses di browser apa pun.

---

## 🎮 Cara Bermain & Kontrol Tombol

| Fitur / Karakter | Tombol Kontrol |
| :--- | :--- |
| **Player 1 (Lingkaran Biru)** | Tombol **W** (Atas), **A** (Kiri), **S** (Bawah), **D** (Kanan) |
| **Player 2 (Lingkaran Merah)** | Tombol **Arah Panah** (Up, Down, Left, Right) |
| **Ganti Mode (VS AI / 2P)** | Tekan Tombol **`M`** |

### 📋 Aturan Permainan:
1. Pilih mode permainan dengan menekan tombol **`M`** (*Lawan AI* atau *Lokal 2 Player*).
2. Kumpulkan bintang/koin sebanyak-banyaknya untuk mendapatkan poin.
3. Habiskan semua koin di arena untuk naik ke level berikutnya dan dapatkan tambahan waktu.
4. Pemain/AI dengan poin terbanyak saat waktu habis adalah pemenangnya!

---

## 🚀 Teknologi yang Digunakan

* **HTML5 & CSS3** - Struktur dan Tampilan
* **JavaScript (ES6+)** - Logika Permainan & AI
* **[Phaser 3](https://phaser.io/)** - HTML5 Game Framework / Engine 2D
* **Web Audio API** - Efek Suara (SFX) Synthesizer

---

## 🛠️ Cara Menjalankan Game Secara Lokal

1. *Clone* atau unduh *repository* ini:
   ```bash
   git clone [https://github.com/NarevaRp/neon-arena.git](https://github.com/NarevaRp/neon-arena.git)
