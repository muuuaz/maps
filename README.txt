R3PRO SOCIAL API — CLOUDFLARE WORKER

1. Buat Cloudflare Worker dan KV namespace. Binding KV harus bernama R3PRO_KV.
2. Deploy file worker.js.
3. Atur Worker variables:
   APP_ORIGIN = origin GitHub Pages, contoh https://USERNAME.github.io
   APP_URL = alamat situs lengkap termasuk subpath, contoh https://USERNAME.github.io/navEU5/
   WORKER_ORIGIN = URL Worker, contoh https://r3pro-social-api.USER.workers.dev
   GEMINI_MODEL = gemini-2.5-flash
4. Atur Worker secrets:
   META_CLIENT_ID, META_CLIENT_SECRET
   TIKTOK_CLIENT_KEY, TIKTOK_CLIENT_SECRET
   GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET
   GEMINI_API_KEY
5. Daftarkan callback HTTPS persis seperti berikut pada dashboard tiap penyedia:
   https://YOUR-WORKER.workers.dev/auth/instagram/callback
   https://YOUR-WORKER.workers.dev/auth/tiktok/callback
   https://YOUR-WORKER.workers.dev/auth/google/callback
6. Buka menu SOCIAL AI di R3PRO dan simpan URL Worker.

PENTING
- Jangan taruh client secret atau Gemini API key di index.html atau repository publik.
- Instagram Login ditujukan untuk akun profesional yang memenuhi syarat dan izin Meta.
- TikTok membutuhkan aplikasi terdaftar, produk Login Kit, dan redirect URI web yang benar.
- Google OAuth memerlukan consent screen dan konfigurasi redirect URI.
- Persetujuan aplikasi, review, kuota dan kelayakan akun ditentukan oleh masing-masing penyedia.
- Token akses disimpan di KV Worker; browser hanya menyimpan session handle. Ticket callback sekali pakai berlaku 90 detik.
- Starter ini mendukung satu sesi penyedia aktif per browser. Login penyedia lain mengganti sesi aktif; agregasi multi-akun memerlukan peningkatan backend berikutnya.
- Untuk produksi publik multi-user, tambahkan rate limit, refresh-token rotation, kontrol sesi pengguna, audit log, dan kebijakan enkripsi/retensi token.
- Logout menghapus sesi R3PRO, tetapi izin aplikasi mungkin masih tercantum di pengaturan akun penyedia sampai dicabut di sana.
