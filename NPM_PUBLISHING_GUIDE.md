# 📦 Panduan Mendaftar & Publish ke npm — `kacaurajxz-v2`

Panduan ini untuk kamu yang ingin mem-publish paket skill ini (atau versi
modifikasimu) ke [npmjs.com](https://www.npmjs.com) supaya bisa diinstall
siapa saja lewat `npm install`.

---

## 1. Prasyarat

- Install [Node.js](https://nodejs.org) (sudah termasuk `npm`).
- Cek versi:
  ```bash
  node -v
  npm -v
  ```

## 2. Daftar Akun npm

1. Buka https://www.npmjs.com/signup
2. Isi **username**, **email**, **password** → verifikasi email kamu.
3. (Opsional tapi disarankan) Aktifkan **2FA** di *Account Settings → 2FA* untuk
   keamanan publish.

## 3. Login dari Terminal

```bash
npm login
```
Masukkan username, password, email, lalu masukkan OTP jika 2FA aktif.
Cek status login:
```bash
npm whoami
```

## 4. Siapkan `package.json`

Paket ini sudah menyertakan `package.json` contoh. Pastikan field berikut
kamu sesuaikan sebelum publish:

```json
{
  "name": "kacaurajxz-v2",
  "version": "2.0.0",
  "description": "Skill analisis & replikasi gaya editing video pendek ala Kacaurus",
  "main": "SKILL.md",
  "files": ["SKILL.md", "README.md", "UNIVERSAL_AI_GUIDE.md", "LICENSE"],
  "keywords": ["ai-skill", "video-editing", "claude-skill", "tiktok", "editing-style"],
  "author": "kacaurajxz",
  "license": "MIT"
}
```

> ⚠️ Nama paket (`name`) harus **unik** di seluruh registry npm. Jika
> `kacaurajxz-v2` sudah dipakai orang lain, gunakan scoped package:
> `@username-kamu/kacaurajxz-v2`.

## 5. Cek Nama Paket Tersedia

```bash
npm view kacaurajxz-v2
```
Jika muncul error "404 Not Found" → nama masih tersedia. Jika muncul data
paket → nama sudah dipakai, ganti nama atau pakai scoped package.

## 6. Dry-Run (Simulasi) Sebelum Publish

```bash
npm pack --dry-run
```
Ini menampilkan daftar file yang akan ikut terpublish tanpa benar-benar
mempublish — gunakan untuk memastikan tidak ada file sensitif ikut terbawa.

## 7. Publish

Untuk paket publik biasa:
```bash
npm publish
```

Untuk **scoped package** (`@username/kacaurajxz-v2`) agar publik (bukan private):
```bash
npm publish --access public
```

## 8. Update Versi Berikutnya

Gunakan [semantic versioning](https://semver.org/):
```bash
npm version patch   # 2.0.0 -> 2.0.1 (bugfix)
npm version minor    # 2.0.0 -> 2.1.0 (fitur baru, backward-compatible)
npm version major    # 2.0.0 -> 3.0.0 (breaking change)
npm publish
```

## 9. Verifikasi

Cek halaman paket kamu di:
```
https://www.npmjs.com/package/kacaurajxz-v2
```
Lalu test install di direktori lain:
```bash
mkdir test-install && cd test-install
npm install kacaurajxz-v2
```

## 10. Checklist Sebelum Publish

- [ ] `package.json` → `name`, `version`, `description` sudah benar
- [ ] `LICENSE` sudah ada (MIT atau sesuai kebutuhan)
- [ ] `README.md` sudah final (ini yang tampil di halaman npm)
- [ ] Tidak ada data sensitif/pribadi ikut dalam `files`
- [ ] Sudah login (`npm whoami` berhasil)
- [ ] Sudah cek nama paket tersedia

---

<p align="center"><i>Selamat mem-publish — jaga versi tetap konsisten dengan tag v2.</i></p>
