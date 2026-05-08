# Scrabble 2Kelinci

[![English Badge](https://img.shields.io/badge/Language-English-blue)](#-english) [![Indonesian Badge](https://img.shields.io/badge/Bahasa-Indonesia-red)](#-indonesia)

---

## 🇬🇧 English

A Command-Line Interface (CLI) based Scrabble game written in C. This project was developed as an assignment for the **Fundamentals of Programming (Dasar-Dasar Pemrograman)** course.

### 👥 Authors
- **Farras** - [bamoebin](https://github.com/bamoebin)
- **Nieto** - [incognieto](https://github.com/incognieto)

### ✨ Features
- **Player vs Player (P1 vs P2)**: Play Scrabble locally with a friend.
- **Highscores System**: Automatically saves and sorts match results in `data/scores.txt`.
- **In-game Guide**: Built-in complete rules and instructions on how to play Scrabble.
- **Interactive CLI Interface**: Text-based UI with clean layouts and ASCII art.

### 🛠️ Prerequisites
- C Compiler (e.g., `gcc` from MinGW for Windows).
- POSIX Threads (`pthread`) library support.

### 🚀 How to Compile and Run
1. Open your terminal/command prompt and navigate to the project directory.
2. Compile the source code using `gcc` with the `-pthread` flag:
   ```bash
   gcc main.c src\header.c -o MAIN.exe -pthread
   ```
3. Run the generated executable file:
   ```bash
   .\MAIN.exe
   ```

---

## 🇮🇩 Indonesia

Sebuah permainan Scrabble berbasis *Command-Line Interface* (CLI) yang ditulis menggunakan bahasa C. Proyek ini dikembangkan sebagai tugas untuk mata kuliah **Dasar-Dasar Pemrograman**.

### 👥 Penulis
- **Farras** - [bamoebin](https://github.com/bamoebin)
- **Nieto** - [incognieto](https://github.com/incognieto)

### ✨ Fitur
- **Player vs Player (P1 vs P2)**: Bermain Scrabble secara lokal bersama teman.
- **Sistem Highscore**: Menyimpan dan mengurutkan hasil pertandingan secara otomatis ke dalam `data/scores.txt`.
- **Panduan (Guide)**: Panduan bawaan dan aturan lengkap tentang cara bermain Scrabble.
- **Antarmuka CLI Interaktif**: Pengalaman bermain dengan UI berbasis teks yang rapi serta *ASCII art*.

### 🛠️ Persyaratan Sistem
- C Compiler (contoh: `gcc` dari MinGW untuk pengguna Windows).
- Dukungan library POSIX Threads (`pthread`).

### 🚀 Cara Kompilasi dan Menjalankan Program
1. Buka terminal Anda dan pastikan berada di dalam direktori proyek ini.
2. Kompilasi *source code* menggunakan `gcc` dengan tambahan flag `-pthread`:
   ```bash
   gcc main.c src\header.c -o MAIN.exe -pthread
   ```
3. Jalankan file *executable* yang telah dibuat:
   ```bash
   .\MAIN.exe
   ```
