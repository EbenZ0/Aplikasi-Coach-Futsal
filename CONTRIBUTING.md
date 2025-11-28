# Panduan Kontribusi

Terima kasih atas minat Anda untuk berkontribusi pada Aplikasi Coach Futsal! 🎉

## Bagaimana Cara Berkontribusi

### Melaporkan Bugs
- Periksa apakah bug sudah dilaporkan di Issues
- Jika belum ada, buat issue baru dengan:
  - Deskripsi jelas tentang masalah
  - Langkah untuk mereproduksi
  - Versi Flutter dan sistem operasi yang digunakan
  - Screenshot jika relevan

### Mengusulkan Fitur
- Buka issue dengan label `enhancement`
- Jelaskan fitur yang diinginkan dan use case-nya
- Tunggu feedback sebelum mulai development

### Pull Request

1. **Fork** repository
2. **Buat branch** fitur Anda:
   ```bash
   git checkout -b feature/nama-fitur
   ```
3. **Commit** perubahan dengan pesan yang jelas:
   ```bash
   git commit -m 'Add: deskripsi fitur'
   ```
4. **Push** ke branch Anda:
   ```bash
   git push origin feature/nama-fitur
   ```
5. **Buat Pull Request** dengan deskripsi detail

## Standar Code

- Ikuti Flutter dan Dart style guide
- Jalankan `flutter analyze` sebelum commit
- Gunakan meaningful variable names
- Tambahkan comments untuk logic yang kompleks
- Format code dengan `flutter format`

## Testing

- Tambahkan unit tests untuk fitur baru
- Jalankan `flutter test` sebelum submit PR
- Pastikan semua tests pass

## Commit Message Guidelines

- `Add:` - Fitur baru
- `Fix:` - Bug fix
- `Refactor:` - Perubahan kode tanpa logic baru
- `Docs:` - Dokumentasi
- `Test:` - Penambahan/modifikasi tests

Contoh: `Add: feature untuk export laporan penilaian`

## Code of Conduct

- Bersikap hormat terhadap semua kontributor
- Hindari diskriminasi atau bahasa yang tidak pantas
- Saling membantu dan berbagi pengetahuan

## Questions?

Jika ada pertanyaan, buat discussion atau hubungi maintainer.

---

Terima kasih atas kontribusi Anda! 🙏
