# Interpretasi Week 3: Tree 16S rRNA lima bacteria

Tree dibuat di Galaxy (usegalaxy.org): satu 16S rRNA gene terpanjang per genome, alignment MAFFT (`--auto`, 1.543 kolom), tree FastTree (GTR+CAT), lalu di-root di iTOL dengan *Pseudomonas aeruginosa* PAO1 sebagai outgroup.

**Urutan percabangan setelah di-root:**
*Pseudomonas* → *Klebsiella* → *Salmonella* → (*E. coli* + *Shigella*)

| Dibandingkan dengan *E. coli* K-12 | Base berbeda | Kolom gap |
|---|---|---|
| *Shigella flexneri* 301 | 17 | 0 |
| *Salmonella enterica* LT2 | 38 | 1 |
| *Klebsiella pneumoniae* HS11286 | 40 | 3 |
| *Pseudomonas aeruginosa* PAO1 | 218 | 6 |

## 1. Organism mana yang paling dekat dengan *E. coli* K-12?

*Shigella flexneri* 301. Keduanya berpasangan dalam satu clade, dan sequence 16S-nya hanya berbeda 17 dari 1.542 base (kemiripan sekitar 98,9%). Kalau hanya melihat nama, hasil ini tidak sesuai dugaan karena *Shigella* dan *Escherichia* adalah genus yang berbeda.

## 2. *Shigella* berada di samping *E. coli*: masalah pada tree atau pada namanya?

Pada namanya. Secara filogenetik *Shigella* termasuk *E. coli*, tetapi dulu dipisahkan berdasarkan ciri biokimia dan kepentingan klinis (Devanga Ragupathi dkk., 2017). Analisis whole genome juga tidak mendukung pemisahan keduanya sebagai genus yang berbeda (Pettengill dkk., 2016). Jadi tree ini konsisten dengan bukti genomic, sedangkan nama *Shigella* dipertahankan dari klasifikasi lama.

Catatan: tree ini hanya memuat satu strain *E. coli*, sehingga yang terlihat adalah *Shigella* di samping *E. coli*. Untuk menguji apakah *Shigella* berada di dalam *E. coli*, perlu beberapa strain *E. coli*.

## 3. Apakah 16S dapat membedakan *E. coli* dan *Shigella* dengan baik?

Tidak cukup baik.

- Support value clade *E. coli* + *Shigella* adalah 0,997. Artinya pengelompokan keduanya sebagai pasangan terdekat didukung kuat. Angka ini tidak berarti keduanya mudah dibedakan.
- Branch length keduanya pendek: 0,0029 (*E. coli*) dan 0,0086 (*Shigella*), total sekitar 0,011. Jarak *E. coli* ke *Pseudomonas* sekitar 0,18.
- Kemiripan 98,9% masih di atas batas 98,65% yang diusulkan untuk membedakan dua species dengan 16S (Kim dkk., 2014).
- Sebagian besar perbedaannya (12 dari 17 base) mengumpul di dua daerah pendek: 4 base di posisi 80–93 dan 8 base di posisi 1.002–1.023. Jadi sinyalnya terutama berasal dari sedikit bagian gene.

Literatur juga menyimpulkan bahwa 16S tidak dapat diandalkan untuk memisahkan *E. coli* dan *Shigella* (Devanga Ragupathi dkk., 2017). Untuk itu lebih tepat memakai whole genome.

## 4. Mengapa *Pseudomonas* dibutuhkan?

*Pseudomonas* adalah outgroup, yaitu kerabat paling jauh yang dipakai untuk menentukan letak root. FastTree menghasilkan unrooted tree, sehingga arah percabangannya belum diketahui.

Tanpa outgroup, kita hanya tahu siapa yang dekat dengan siapa, tetapi tidak tahu kelompok mana yang bercabang lebih dulu. Contohnya terlihat pada hasil ini: sebelum di-root, *Klebsiella* tampak berpasangan dengan *Pseudomonas* (support 0,954). Setelah di-root, angka 0,954 itu ternyata mendukung clade *Salmonella* + *E. coli* + *Shigella*, dan *Klebsiella* adalah cabang pertama di antara empat anggota Enterobacterales.

## 5. Satu keterbatasan tree dari satu gene

Tree ini menggambarkan sejarah satu gene, yang belum tentu sama dengan sejarah seluruh genome. 16S juga berubah lambat sehingga kurang tajam untuk kerabat yang sangat dekat, dan satu genome dapat memiliki beberapa copy yang tidak identik. Di sini hanya satu copy per genome yang dipakai, sehingga jarak pendek seperti *E. coli*–*Shigella* dapat sedikit berubah jika copy lain yang dipilih. Hasilnya sebaiknya dibandingkan dengan tree dari banyak gene atau whole genome.

## Kesimpulan

Kelima bacteria mengelompok sesuai taxonomy: empat anggota Enterobacterales bersatu dan *Pseudomonas* terpisah jauh. Pengecualiannya adalah *Shigella*, yang secara nama merupakan genus sendiri tetapi pada tree berpasangan erat dengan *E. coli*. Tree ini tetap merupakan hipotesis dari satu gene.

## Referensi

- Devanga Ragupathi, N. K., dkk. (2017). Accurate differentiation of *Escherichia coli* and *Shigella* serogroups: challenges and strategies. *New Microbes and New Infections*, 21, 58–62. https://doi.org/10.1016/j.nmni.2017.09.003
- Kim, M., dkk. (2014). Towards a taxonomic coherence between average nucleotide identity and 16S rRNA gene sequence similarity for species demarcation of prokaryotes. *IJSEM*, 64, 346–351. https://doi.org/10.1099/ijs.0.059774-0
- Pettengill, E. A., Pettengill, J. B., & Binet, R. (2016). Phylogenetic analyses of *Shigella* and enteroinvasive *Escherichia coli* for the identification of molecular epidemiological markers: whole-genome comparative analysis does not support distinct genera designation. *Frontiers in Microbiology*, 6, 1573. https://doi.org/10.3389/fmicb.2015.01573
