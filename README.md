# CTS Energy Eye — Admin Dashboard

**Languages / Bahasa / 语言:** [English](#english) | [Bahasa Melayu](#bahasa-melayu) | [中文](#中文)

---
---

## English

### Files in this project

| File | Upload to GitHub? | Notes |
|---|---|---|
| `admin_dashboard.html` | ✅ Safe | No credentials embedded. Needs `config.js` in the same folder to run. |
| `config.js` | ❌ DO NOT upload | Holds API keys (Energy Eye + 1NCE) and Firebase config. Listed in `.gitignore`. |
| `.gitignore` | ✅ Safe | Make sure `config.js` is listed in it. |
| `energy_dashboard.html` (customer dashboard) | ✅ Safe | No credentials embedded — each user enters their own API key, stored only in their own browser's localStorage. |

### Setup (new laptop / new clone of the repo)

1. Clone/download the repo.
2. Place `config.js` (get it from your password manager / ask your system admin — **not** from GitHub) in the **same folder** as `admin_dashboard.html`.
3. Open `admin_dashboard.html` (just double-click it — no server needed).
4. If you see "Missing config.js" or "Firebase SDK failed to load" — check that `config.js` is in the right folder, and that you have an internet connection (the Firebase SDK loads from Google's CDN).

### Login (Firebase Authentication)

- Login uses **email + password**, not a single shared password anymore.
- Accounts are managed in the **Firebase console** (project `cts-production`) → **Authentication** → **Users**.

#### Add a new user
1. Firebase console → `cts-production` → **Authentication** → **Users**.
2. Click **"Add user"**.
3. Enter email + password → **Add**.
4. Share the email + password with that person securely (WhatsApp/Signal — not plain email or GitHub).

#### Remove / block a user
1. Firebase console → **Authentication** → **Users**.
2. Tick the checkbox next to their email.
3. Click the trash icon 🗑️.
- Other users are **not affected** — a big improvement over the old single-password system.

#### Note
- **There is no way to add/remove users from within `admin_dashboard.html` itself** — the Firebase SDK running in the browser can only manage the currently signed-in account, not other people's accounts. User management has to happen in the Firebase console.
- Building a "manage users" panel inside the dashboard itself would require a separate Cloud Function backend, plus upgrading the project to the **Blaze plan** (requires a linked credit card, even if usage stays at $0). Not built yet.

### Emergency Reset Token

URL: `admin_dashboard.html?reset=<token from config.js>`

- This **forces a Firebase sign-out** if a session ever gets stuck — it does **NOT** bypass login. You still need a real Firebase account to get back in.
- The token is stored in `config.js` (`RESET_TOKEN`).

### API Proxy (CORS)

- Most API calls (Fleet, Customers, Sites, Status) go straight to the Azure Function.
- `/data` calls (Health Report, CSV Export) **must** go through the Cloudflare Worker proxy (`energy.energyintervention.workers.dev`) — Azure blocks CORS on that endpoint directly.
- Don't change `API_BASE_DATA_PROXY` back to the direct Azure URL — it will break again.

### Firebase API Key (Google Cloud Console)

- Key: `AIzaSyCk3Vq2...` (in `config.js`, under `CTS_FIREBASE_CONFIG`).
- **Application restrictions** must be set to **"None"** in Google Cloud Console (APIs & Services → Credentials) — because the dashboard is opened from `file://` (no referrer), not from a website (`https://...`).
- This is safe — a Firebase `apiKey` is not a real secret (by Google's own design); real access control comes from which accounts exist in Authentication, not from hiding this key.

---
---

## Bahasa Melayu

### Fail dalam projek ni

| Fail | Upload ke GitHub? | Nota |
|---|---|---|
| `admin_dashboard.html` | ✅ Selamat | Tiada credential tertanam. Perlukan `config.js` sekali dalam folder yang sama untuk berfungsi. |
| `config.js` | ❌ JANGAN upload | Simpan API keys (Energy Eye + 1NCE) dan Firebase config. Letak dalam `.gitignore`. |
| `.gitignore` | ✅ Selamat | Pastikan `config.js` ada dalam senarai ni. |
| `energy_dashboard.html` (customer dashboard) | ✅ Selamat | Tiada credential tertanam — setiap user masukkan API key sendiri, disimpan dalam localStorage browser masing-masing sahaja. |

### Setup (laptop baru / repo baru)

1. Clone/download repo.
2. Letak `config.js` (dapatkan dari password manager / minta dari admin sistem — **bukan** dari GitHub) dalam folder yang **sama** dengan `admin_dashboard.html`.
3. Buka `admin_dashboard.html` (double-click terus, tak perlu server).
4. Jika skrin tunjuk "Missing config.js" atau "Firebase SDK failed to load" — semak fail `config.js` ada dalam folder yang betul, dan sambungan internet aktif (Firebase SDK dimuat dari CDN Google).

### Login (Firebase Authentication)

- Login guna **emel + password**, bukan password tunggal lagi.
- Akaun diurus di **Firebase console** (projek `cts-production`) → **Authentication** → **Users**.

#### Tambah user baru
1. Firebase console → `cts-production` → **Authentication** → **Users**.
2. Klik **"Add user"**.
3. Masukkan emel + password → **Add**.
4. Bagitahu user tu emel + password secara selamat (WhatsApp/Signal — bukan email/GitHub biasa).

#### Padam / block user
1. Firebase console → **Authentication** → **Users**.
2. Tick checkbox sebelah emel yang nak dipadam.
3. Klik ikon tong sampah 🗑️.
- User lain **tidak terjejas** — beza besar berbanding sistem password tunggal lama.

#### Nota penting
- **Tiada cara urus user (tambah/padam) terus dari dalam `admin_dashboard.html`** — SDK Firebase yang jalan dalam browser hanya boleh urus akaun sendiri (yang sedang login), bukan akaun orang lain. Urus user kena buat di Firebase console.
- Kalau nak feature "urus user dalam dashboard sendiri" pada masa depan — perlukan Cloud Function (backend berasingan) + upgrade projek ke **Blaze plan** (perlukan kad kredit dikaitkan, walaupun guna boleh kekal $0). Belum dibina.

### Reset Token (emergency)

URL: `admin_dashboard.html?reset=<token dalam config.js>`

- Ini **paksa sign-out** Firebase jika sesi tersangkut — **BUKAN** bypass login. Tetap perlukan akaun Firebase sebenar untuk masuk semula.
- Token disimpan dalam `config.js` (`RESET_TOKEN`).

### API Proxy (CORS)

- Kebanyakan panggilan API (Fleet, Customers, Sites, Status) terus ke Azure Function.
- Panggilan `/data` (Health Report, CSV Export) **wajib** melalui proxy Cloudflare Worker (`energy.energyintervention.workers.dev`) — Azure block CORS untuk endpoint ni secara terus.
- Jangan tukar `API_BASE_DATA_PROXY` balik ke URL Azure terus — akan pecah balik.

### Firebase API Key (Google Cloud Console)

- Key: `AIzaSyCk3Vq2...` (dalam `config.js`, di bawah `CTS_FIREBASE_CONFIG`).
- **Application restrictions** kena set ke **"None"** dalam Google Cloud Console (APIs & Services → Credentials) — sebab dashboard dibuka dari `file://` (tiada referrer), bukan dari website (`https://...`).
- Ini selamat — Firebase `apiKey` bukan secret sebenar (rasmi dari Google), keselamatan sebenar datang dari akaun mana yang wujud dalam Authentication.

---
---

## 中文

> 以下使用**简体中文**。如需**繁体中文**（例如香港团队使用），请告知，我可以另外提供。

### 项目文件说明

| 文件 | 上传到 GitHub？ | 备注 |
|---|---|---|
| `admin_dashboard.html` | ✅ 安全 | 不含任何密码/密钥。需要与 `config.js` 放在同一文件夹才能运行。 |
| `config.js` | ❌ 请勿上传 | 存放 API 密钥（Energy Eye + 1NCE）与 Firebase 配置。已列入 `.gitignore`。 |
| `.gitignore` | ✅ 安全 | 确保其中已包含 `config.js`。 |
| `energy_dashboard.html`（客户仪表板） | ✅ 安全 | 不含任何密码/密钥 — 每位用户自行输入自己的 API 密钥，仅保存在各自浏览器的 localStorage 中。 |

### 设置步骤（新电脑 / 新克隆的仓库）

1. 克隆/下载仓库。
2. 将 `config.js`（从密码管理器获取，或向系统管理员索取 —— **不要**从 GitHub 获取）放到与 `admin_dashboard.html` **相同的文件夹**中。
3. 打开 `admin_dashboard.html`（直接双击即可，无需服务器）。
4. 如果看到 "Missing config.js" 或 "Firebase SDK failed to load" 的提示 —— 请检查 `config.js` 是否在正确的文件夹中，以及网络连接是否正常（Firebase SDK 从 Google 的 CDN 加载）。

### 登录方式（Firebase Authentication）

- 登录现在使用**邮箱 + 密码**，不再是单一共用密码。
- 账号在 **Firebase 控制台**（项目 `cts-production`）→ **Authentication** → **Users** 中管理。

#### 新增用户
1. Firebase 控制台 → `cts-production` → **Authentication** → **Users**。
2. 点击 **"Add user"**。
3. 输入邮箱 + 密码 → **Add**。
4. 通过安全渠道（WhatsApp/Signal —— 不要用普通邮件或 GitHub）告知对方账号密码。

#### 删除 / 停用用户
1. Firebase 控制台 → **Authentication** → **Users**。
2. 勾选该邮箱旁的复选框。
3. 点击垃圾桶图标 🗑️。
- 其他用户**不受影响** —— 这是相较旧版单一密码系统的一大改进。

#### 重要说明
- **无法直接在 `admin_dashboard.html` 内新增或删除用户** —— 浏览器中运行的 Firebase SDK 只能管理当前已登录的账号，无法管理他人账号。用户管理必须在 Firebase 控制台中进行。
- 若日后想在仪表板内建立"用户管理"功能面板，需要额外搭建 Cloud Function 后端，并将项目升级为 **Blaze 方案**（需绑定信用卡，即使实际用量为 $0 也一样）。目前尚未建立此功能。

### 紧急重置令牌（Reset Token）

网址：`admin_dashboard.html?reset=<config.js 中的令牌>`

- 此功能仅会**强制退出 Firebase 登录**，用于会话卡住时使用 —— **并非**绕过登录。重新登录仍需要真实的 Firebase 账号。
- 令牌保存在 `config.js` 中（`RESET_TOKEN`）。

### API 代理（CORS）

- 大部分 API 请求（Fleet、Customers、Sites、Status）直接发送至 Azure Function。
- `/data` 请求（健康报告、CSV 导出）**必须**通过 Cloudflare Worker 代理（`energy.energyintervention.workers.dev`）—— Azure 会直接阻挡该端点的 CORS 请求。
- 请勿将 `API_BASE_DATA_PROXY` 改回直连 Azure 的网址 —— 否则会再次失效。

### Firebase API 密钥（Google Cloud Console）

- 密钥：`AIzaSyCk3Vq2...`（位于 `config.js` 中的 `CTS_FIREBASE_CONFIG`）。
- 必须在 Google Cloud Console（APIs & Services → Credentials）中将 **"Application restrictions"** 设为 **"None"** —— 因为该仪表板是从 `file://`（无 referrer）打开，而非从网站（`https://...`）打开。
- 这样做是安全的 —— Firebase 的 `apiKey` 本身并非真正的机密信息（这是 Google 官方的设计），真正的访问控制来自 Authentication 中存在哪些账号，而非隐藏这个密钥。
