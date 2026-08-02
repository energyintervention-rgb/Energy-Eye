# CTS Energy Eye — Admin Dashboard

## Fail dalam projek ni

| Fail | GitHub? | Nota |
|---|---|---|
| `admin_dashboard.html` | ✅ Selamat | Tiada credential tertanam. Perlukan `config.js` sekali dalam folder yang sama untuk berfungsi. |
| `config.js` | ❌ JANGAN upload | Simpan API keys (Energy Eye + 1NCE) dan Firebase config. Letak dalam `.gitignore`. |
| `.gitignore` | ✅ Selamat | Pastikan `config.js` ada dalam senarai ni. |
| `energy_dashboard.html` (customer dashboard) | ✅ Selamat | Tiada credential tertanam — setiap user masukkan API key sendiri, disimpan dalam localStorage browser masing-masing sahaja. |

## Setup (laptop baru / repo baru)

1. Clone/download repo.
2. Letak `config.js` (dapatkan dari password manager / minta dari admin sistem — **bukan** dari GitHub) dalam folder yang **sama** dengan `admin_dashboard.html`.
3. Buka `admin_dashboard.html` (double-click terus, tak perlu server).
4. Jika skrin tunjuk "Missing config.js" atau "Firebase SDK failed to load" — semak fail `config.js` ada dalam folder yang betul, dan sambungan internet aktif (Firebase SDK dimuat dari CDN Google).

## Login (Firebase Authentication)

- Login guna **emel + password**, bukan password tunggal lagi.
- Akaun diurus di **Firebase console** (projek `cts-production`) → **Authentication** → **Users**.

### Tambah user baru
1. Firebase console → `cts-production` → **Authentication** → **Users**.
2. Klik **"Add user"**.
3. Masukkan emel + password → **Add**.
4. Bagitahu user tu emel + password secara selamat (WhatsApp/Signal — bukan email/GitHub biasa).

### Padam / block user
1. Firebase console → **Authentication** → **Users**.
2. Tick checkbox sebelah emel yang nak dipadam.
3. Klik ikon tong sampah 🗑️.
- User lain **tidak terjejas** — beza besar berbanding sistem password tunggal lama.

### Nota penting
- **Tiada cara urus user (tambah/padam) terus dari dalam `admin_dashboard.html`** — SDK Firebase yang jalan dalam browser hanya boleh urus akaun sendiri (yang sedang login), bukan akaun orang lain. Urus user kena buat di Firebase console.
- Kalau nak feature "urus user dalam dashboard sendiri" pada masa depan — perlukan Cloud Function (backend berasingan) + upgrade projek ke **Blaze plan** (perlukan kad kredit dikaitkan, walaupun guna boleh kekal $0). Belum dibina.

## Reset Token (emergency)

URL: `admin_dashboard.html?reset=<token dalam config.js>`

- Ini **paksa sign-out** Firebase jika sesi tersangkut — **BUKAN** bypass login. Tetap perlukan akaun Firebase sebenar untuk masuk semula.
- Token disimpan dalam `config.js` (`RESET_TOKEN`).

## API Proxy (CORS)

- Kebanyakan panggilan API (Fleet, Customers, Sites, Status) terus ke Azure Function.
- Panggilan `/data` (Health Report, CSV Export) **wajib** melalui proxy Cloudflare Worker (`energy.energyintervention.workers.dev`) — Azure block CORS untuk endpoint ni secara terus.
- Jangan tukar `API_BASE_DATA_PROXY` balik ke URL Azure terus — akan pecah balik.

## Firebase API Key (Google Cloud Console)

- Key: `AIzaSyCk3Vq2...` (dalam `config.js`, di bawah `CTS_FIREBASE_CONFIG`).
- **Application restrictions** kena set ke **"None"** dalam Google Cloud Console (APIs & Services → Credentials) — sebab dashboard dibuka dari `file://` (tiada referrer), bukan dari website (`https://...`).
- Ini selamat — Firebase `apiKey` bukan secret sebenar (rasmi dari Google), keselamatan sebenar datang dari akaun mana yang wujud dalam Authentication.
