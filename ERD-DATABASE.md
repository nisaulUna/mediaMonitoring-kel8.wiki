# [ERD Database](https://drive.google.com/file/d/14ZOgrXJ8qWR4njweG24kgczrVu1Y13g0/view?usp=sharing)

![mediaMonitoring_ERD_kel8 drawio (2)](https://github.com/user-attachments/assets/bf4bef10-5c1f-4f99-8ef8-88581ff6c822)

## Penjelasan Kegunaan Tabel
1.  user : menyimpan data pengguna. Pengguna dibedakan menjadi dua peran (admin/user).

2. project: menyimpan informasi proyek monitoring milik pengguna.

3. keywords : menyimpan kata kunci yang dimasukkan pengguna dalam tiap proyek untuk dicari di media digital.

4. media_mentions : menyimpan hasil pencarian berupa kalimat atau paragraf dari media yang menyebutkan keyword.

5. media_sources : menyimpan informasi sumber media.

6. sentiment_analysis : menyimpan hasil analisis sentimen dari tiap mention (positif, negatif, atau netral).

7. reports : menyimpan laporan hasil monitoring berdasarkan proyek.

8. log_activities : menyimpan aktivitas login dan sign up pengguna dalam sistem.