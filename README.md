# Diet Flex Tracker

Website statis untuk monitoring kalori dan kebutuhan diet.

## Fitur
- Profil tubuh: nama, umur, gender, berat, tinggi, target berat
- Pilihan aktivitas harian
- Pilihan goal: cutting, defisit ringan, maintenance, lean bulk, bulking
- Hitung BMI, BMR, TDEE, dan target kalori otomatis
- Target makro otomatis: protein, lemak, karbo
- Log makanan per tanggal
- Export/import backup JSON
- Data tersimpan di browser via localStorage

## Deploy ke GitHub Pages
1. Extract ZIP ini.
2. Buat repo baru di GitHub, misalnya `diet-flex-tracker`.
3. Upload semua file:
   - `index.html`
   - `style.css`
   - `app.js`
   - `README.md`
4. Buka repo > Settings > Pages.
5. Source: Deploy from a branch.
6. Branch: main.
7. Folder: /root.
8. Save.

URL akan jadi:
`https://USERNAME.github.io/diet-flex-tracker/`

## Deploy via terminal
```bash
git init
git add .
git commit -m "Initial diet flex tracker"
git branch -M main
git remote add origin https://github.com/USERNAME/diet-flex-tracker.git
git push -u origin main
```

Ganti `USERNAME` dengan username GitHub kamu.
