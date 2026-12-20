# Grid 2WAY Calc — Proyek Android (siap-build APK)

Kalkulator **Avg · Pyr · Hybrid Grid 2 Arah** untuk Android — replika logika lot & BEP
dari **EA INVINITY PRIME 5 (MT5)**: `CalcLot()`, `ExecuteGrid2Way()`, `GetCachedDistance()`,
`NormalizeLot()`, dan `grid.avgPrice` (BEP tertimbang volume).

Aplikasinya adalah WebView yang memuat satu file HTML offline (`app/src/main/assets/index.html`).
**Tanpa izin internet, tanpa dependensi eksternal** — semua perhitungan berjalan di perangkat.

---

## 🚀 Cara paling mudah: compile APK gratis di GitHub Actions (tanpa install apa pun)

1. **Upload proyek ini ke GitHub**
   - Lewat web: buat repo baru → *uploading an existing file* → seret semua isi folder ini → Commit.
   - Lewat terminal:
     ```bash
     git init && git add -A && git commit -m "Grid 2WAY Calc v1.0"
     git remote add origin https://github.com/USERNAMA/grid2way-calc.git
     git push -u origin main
     ```
2. **Build otomatis berjalan** saat push masuk (atau tab **Actions** → *Build APK* → **Run workflow**).
   Build butuh ± 3–6 menit; progres bisa dipantau di tab Actions.
3. **Unduh APK**: buka run yang hijau → bagian **Artifacts** → `Grid2WayCalc-APK`
   (berisi `Grid2WayCalc-v1.0-debug.apk`). Artifact disimpan 30 hari.
4. **Pasang di HP Android**: kirim APK ke HP (WhatsApp/Drive/USB) → buka file.
   Android akan meminta izin *Install unknown apps* untuk sumber itu → izinkan → **Install**.
5. (Opsional) **Simpan workflow hasilnya sebagai release**: di halaman run, artifact bisa
   dilampirkan ke *Release* lewat menu release GitHub bila ingin tautan permanen.

> APK ini **debug-signed** — resmi untuk dipasang sendiri & dibagikan; untuk naik ke
> Play Store nanti perlu keystore rilis sendiri (bisa ditambahkan belakangan).

## 💻 Alternatif: build di PC dengan Android Studio

1. Install [Android Studio](https://developer.android.com/studio) (butuh ± 6 GB disk).
2. **Open** folder proyek ini. Jika diminta wrapper Gradle, pilih saran Android Studio
   (*use Gradle from: wrapper*), atau jalankan sekali di terminal: `gradle wrapper --gradle-version 8.10.2`
3. Tunggu sync selesai → menu **Build → Build Bundle(s)/APK(s) → Build APK(s)**.
4. APK muncul di `app/build/outputs/apk/debug/app-debug.apk`.
5. Pasang di HP: hubungkan HP (USB debugging) lalu **Run ▶**, atau salin APK manual.

## 📱 Tanpa APK sama sekali (fallback cepat)

File `app/src/main/assets/index.html` adalah aplikasi utuh yang berdiri sendiri —
kirim ke HP dan buka dengan Chrome, lalu *Add to Home screen*: tampil seperti aplikasi
(ikon dan fullscreen) dan tetap offline. Ini jalur tercepat kalau hanya ingin dipakai sendiri.

---

## 🧮 Apa yang dihitung aplikasi (logika EA)

| Bagian EA | Replika di aplikasi |
| --- | --- |
| `CalcLot()` | Lot = Base + (LM−1)×FixedInc (INCREMENT) · Base×mult^(LM−1) dibatasi MaxMultiplier & Base×MaxMult (MULTIPLIER) · OFF |
| `NormalizeLot()` | Clamp [MinLot, MaxLotSize] + pembulatan ke LotStep — aritmetika binary float sama seperti MQL5 |
| Level Multiplier | BY_LEVEL: `INT(level÷step)+1` · BY_COUNT: `INT((posisi+estimasiSisiLain)÷step)+1` |
| Chain AWAY | Saat harga melawan → parameter Averaging (default EA: ×1.1, step 20, jarak 100 pts) |
| Chain TOWARD | Saat harga menguntungkan → parameter Pyramiding (default EA: ×0.9, step 10000, jarak 100 pts) |
| `GetCachedDistance()` | 2WAY: kedua chain pakai GridTrueDistance · HYBRID: away=AvgDist, toward=PyrDist |
| `grid.avgPrice` | BEP = Σ(harga×lot) ÷ Σ(lot), termasuk base order |
| MaxPositions | TOTAL hanya menjumlahkan level ≤ MaxChain = MaxPositions−1 |

Fitur aplikasi: 4 tab (Simulasi · BEP · Setelan · Info), simulator 25 level/chain dengan
lot, volume kumulatif, BEP berjalan, floating P/L per level, total dalam batas MaxPos,
estimasi margin; kalkulator BEP posisi berjalan + helper "berapa lot tambahan agar BEP
pindah ke harga target" (q = TotalLot×(BEP−Y)÷(Y−X)); setelan tersimpan otomatis di HP.

Angka model sudah diverifikasi silang dengan mirror Python logika EA
(**744 pemeriksaan, 0 selisih**) yang sebelumnya lulus audit terhadap workbook Excel
hasil recalc LibreOffice (skenario default, agresif SELL MULTIPLIER, HYBRID, dan manual).

## ⚠️ Catatan penting

- P/L **belum memasukkan spread, komisi, swap**; sesuaikan *Point size* dan
  *USD/point/lot* dengan simbol & broker Anda (XAUUSD 3-digit: point 0.01, USD/pt 1.0).
- Simulator mengasumsikan level terisi berurutan per chain; kondisi riil kedua chain bisa
  bergantian terisi — untuk posisi berjalan gunakan tab **BEP**.
- Grid tanpa SL berisiko floating loss membengkak saat trend kuat. Uji dulu di
  Strategy Tester MT5 sebelum akun riil.
- `targetSdk 34` sengaja dipilih agar WebView tidak terpotong status bar (edge-to-edge
  Android 15); bila nanti mau naik ke Play Store, targetSdk perlu dinaikkan sesuai kebijakan.

## 📁 Struktur proyek

```
.github/workflows/build-apk.yml   ← workflow compile APK otomatis
settings.gradle · build.gradle · gradle.properties
gradle/wrapper/gradle-wrapper.properties
app/build.gradle                  ← namespace com.grid2way.calc, minSdk 24
app/src/main/AndroidManifest.xml
app/src/main/java/com/grid2way/calc/MainActivity.kt   ← WebView wrapper
app/src/main/res/                 ← tema gelap + ikon launcher (5 densitas)
app/src/main/assets/index.html    ← aplikasi kalkulator (offline, satu file)
```
