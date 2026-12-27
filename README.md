# My BRSP Project

**Bioinformatics Research Starter Program · OmicsLite**

Template Repositori ini adalah ruang kerja kita selama BRSP. Semua analisis dijalankan di **GitHub Codespaces**: komputer Linux di cloud yang terbuka langsung di browser, dengan semua tools bioinformatika sudah terpasang. Jadi kita tidak perlu meng-install apa pun di komputer kita sendiri.

## Memulai codespace

1. Di halaman repositori ini, klik tombol hijau **Code**.
2. Buka tab **Codespaces**, lalu klik **Create codespace on main**.
3. Tunggu proses setup selesai. **Pertama kali memakan waktu sekitar 3–6 menit** karena tools sedang di-install. Kita akan melihat log setup; biarkan sampai selesai.
4. Setelah VS Code muncul di browser, buka terminal: menu **☰ → Terminal → New Terminal**.
5. Cek apakah tools sudah siap dengan mengetik:

   ```bash
   prokka --version
   datasets --version
   ```

   Jika berhasil, hasilnya adalah `prokka 1.15.6` dan `datasets version: 18.x.x`.

Di waktu selanjutnya, buka **Code → Codespaces** lalu klik codespace yang sudah ada. Codespace akan terbuka lagi dengan tools dan file yang kita miliki masih lengkap.

## Weekly Task

| Minggu | Panduan |
|---|---|
| 2 · Genome Annotation| [`week2/week2_annotation.sh`](week2/week2_annotation.sh) |
| 3 · Phylogenetics | [`week3/week3_phylogenetics.sh`](week3/week3_phylogenetics.sh) |
| 4–5 · Project | *tersedia di Minggu 4* |

[Galaxy Result for Week 2](https://galaxy-main.usegalaxy.org/u/bimo-hadi/h/brsp-week-2-e-coli-k-12-annotation)

[Galaxy Result for Week 3](https://galaxy-main.usegalaxy.org/u/bimo-hadi/h/brsp-week-3-16s-tree)

**Cara mengikuti panduan:** buka file panduan di editor, lalu salin satu blok perintah setiap kali ke terminal. Shortcut: blok baris yang ingin dijalankan, tekan **Ctrl+Shift+P** (Mac: **Cmd+Shift+P**), lalu pilih **"Terminal: Run Selected Text in Active Terminal"**.

## Hasil Week 2: Annotation *E. coli* K-12

**Tabel 3. Sanity check hasil annotation**

| Uji | Hasil (Prokka) | Harapan | Mengapa hasil ini masuk akal |
|---|---|---|---|
| Genes per kb | 0,93 | Sekitar 0,9–1,0 (Blattner et al., 1997) | 4.305 CDS ÷ 4.641,652 kb. Genom bakteri padat gen; K-12 pada publikasi awalnya juga 4.288 gen ÷ 4.639,221 kb = 0,92. |
| % hypothetical protein | 15% (665 dari 4.305 CDS) | Sebagian normal; sangat tinggi = tanda bahaya | 85% CDS (3.640 gen) punya nama; K-12 organisme model yang sangat banyak diteliti, jadi gennya ada di database. |
| 16S copies | 7 | 7 untuk *E. coli* | K-12 punya 7 operon rRNA (Blattner et al., 1997), tiap operon satu 16S; genom complete, tidak ada yang hilang. |
| rRNA genes | 22 | Sekitar 22 | 7 operon × (16S + 23S + 5S) = 21, ditambah 1 copy 5S. Sama dengan NCBI. |
| tRNA genes | 88 | Sekitar 85–90 | Di dalam kisaran harapan dan hanya beda 2 gen dari NCBI (86). |

Angka dari run Codespaces (folder `week2`). Pada run Galaxy, hypothetical protein 642 (14,9%); angka lainnya sama.

**Tabel 4. Perbandingan annotation Prokka dan NCBI**

| Uji | Prokka | NCBI | Cukup dekat? | Mengapa selisih ini wajar |
|---|---|---|---|---|
| Protein-coding genes | 4.305 | 4.290 | Ya, +15 gen (0,35%) | Tool berbeda (Prodigal vs pipeline NCBI) memutuskan gen pendek sedikit berbeda. |
| rRNA genes | 22 | 22 | Ya, identik | Gen rRNA panjang (16S sekitar 1.500 bp) sehingga mudah dikenali kedua tool. |
| tRNA genes | 88 | 86 | Ya, +2 gen (2,3%) | Gen pendek paling sulit diprediksi dan Prokka memakai Aragorn. |

![Poster anotasi genom E. coli K-12 MG1655](week2/poster_week2.png)

## Hasil Week 3: Tree 16S rRNA

| Organism | Peran | Copy 16S | Panjang 16S terpilih (bp) | Base berbeda dari *E. coli* K-12 |
|---|---|---|---|---|
| *Escherichia coli* K-12 | Genome hasil annotation Week 2 | 7 | 1.542 | 0 |
| *Shigella flexneri* 301 | Kerabat terdekat | 7 | 1.542 | 17 |
| *Salmonella enterica* LT2 | Kerabat dekat | 7 | 1.543 | 38 |
| *Klebsiella pneumoniae* HS11286 | Kerabat yang lebih jauh | 8 | 1.539 | 40 |
| *Pseudomonas aeruginosa* PAO1 | Outgroup | 4 | 1.536 | 218 |

![Tree 16S rRNA lima bacteria](week3/tree_16S.png)

Jawaban interpretasi: [`week3/interpretation.md`](week3/interpretation.md)

## Menyimpan pekerjaan

File kita tetap tersimpan di codespace, tetapi **portofolio hasil BRSP kita adalah repositori GitHub ini**. Simpan ke GitHub setiap kali selesai bekerja:

```bash
git add .
git commit -m "Minggu 2: annotation E. coli K-12"
git push
```

File berukuran besar (genome yang diunduh dan sebagian output Prokka) otomatis dilewati oleh file `.gitignore`.

## Gunakan Free Hour dengan bijak

GitHub memberi akun pribadi jatah jam Codespaces gratis setiap bulan. Jatah ini lebih dari cukup untuk BRSP, asalkan kamu:

- **Menghentikan codespace setiap selesai bekerja**: **Code → Codespaces → ⋯ → Stop codespace**. (Codespace juga berhenti sendiri setelah 30 menit tanpa aktivitas.)
- **Hanya memakai satu codespace** untuk BRSP. Hapus codespace lain di [github.com/codespaces](https://github.com/codespaces).

## Need help?

| Masalah | Solusi |
|---|---|
| `command not found: prokka` | Buka terminal **baru**. Masih tidak ada? Cek log setup: `tail -n 20 ~/brsp-setup.log` |
| Muncul pesan **SETUP BRSP GAGAL**, atau tools tidak ditemukan | Jalankan ulang setup di terminal: `bash .devcontainer/setup.sh` (sekitar 2–5 menit). Masih gagal? Kirim 20 baris terakhir dari `~/brsp-setup.log` ke TA |
| Codespace terbuka dalam **recovery mode** | Tekan **Ctrl+Shift+P** (Mac: **Cmd+Shift+P**) → **Codespaces: Rebuild Container** |
| Codespace tidak mau jalan, atau free hour habis | Hapus codespace lama di [github.com/codespaces](https://github.com/codespaces), lalu hubungi TA |

Untuk masalah lain, tulis di grup WhatsApp kelompok dengan menyertakan: langkah yang sedang dikerjakan, pesan error lengkap (salin-tempel), dan apa saja yang sudah kamu coba.
