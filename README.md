# all-mo-diary

## 中文

全心日記（all-mo-diary）是一天一篇的 Android 日記 App。這個 repo 本身不部署，只用 git submodule 把三個子系統掛在一起，另外放了兩個整理字體與條款的小工具。各子系統的設計與建置步驟，請看它們自己的 README。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| `all-mo-diary-app/` | [beethoreven/all-mo-diary-app](https://github.com/beethoreven/all-mo-diary-app) | Android APK，放在這個 repo 的 GitHub Release |
| `all-mo-diary-web/` | [all-mo-diary/all-mo-diary-web](https://github.com/all-mo-diary/all-mo-diary-web) | 網站與管理後台，GitHub Pages |
| `router-backend/` | [beethoreven/router-backend](https://github.com/beethoreven/router-backend) | 好幾個 App 共用的後端（Render），全心日記的 API 在 `/all-mo-diary` |
| `all-mo-diary-playwright/` | [beethoreven/all-mo-diary-playwright](https://github.com/beethoreven/all-mo-diary-playwright) | 不部署；網站、管理後台與後端 API 的端對端測試，只在本機執行 |

### 工具

| 檔案 | 用途 |
|---|---|
| `tools/字體瘦身.command` | 把字體縮成只含常用字的版本（雙擊後把字體檔拖進視窗），給 App 的字體清單用 |
| `tools/sync_texts.sh` | 把 App 內建的使用者條款與隱私權政策複製到網站，讓兩邊永遠是同一份 |

### 使用方式

**第一次拿到全部程式碼：**
```bash
git clone --recurse-submodules https://github.com/beethoreven/all-mo-diary.git
```

**已經 clone 過，只是要把子模組抓齊：**
```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**
```bash
cd all-mo-diary-web
git pull origin main
cd ..
git add all-mo-diary-web
git commit -m "Update all-mo-diary-web submodule pointer"
```

最後的 `git add` 與 `git commit` 不能省略：這個 repo 記的是每個子模組停在哪一個 commit，沒有更新這個指標，別人 clone 下來拿到的還是舊版本。

### 上線 SOP

App、網站、後端與 Google 登入要互相填對方的設定才能運作，所以步驟寫在這裡：

1. **Google Cloud**：建立專案，在「API 和服務 → 憑證」建一個「網頁應用程式」類型的 OAuth 用戶端。「已授權的 JavaScript 來源」填網站的來源（`https://all-mo-diary.github.io`，只有網域、不含路徑）。App 與網站都用這一個用戶端 ID。
2. **資料庫**：建一個 PostgreSQL 資料庫（例如 Neon 的免費方案），選跟後端同一區。資料表在後端第一次連線時自動建立。
3. **後端**：照 `router-backend` 的 README 部署，加上全心日記的環境變數（都帶 `ALL_MO_DIARY__` 前綴）：

   | 變數 | 必填 | 說明 |
   |---|---|---|
   | `ALL_MO_DIARY__DATABASE_URL` | 是 | 第 2 步的連線字串 |
   | `ALL_MO_DIARY__GOOGLE_CLIENT_ID` | 是 | 第 1 步的用戶端 ID |
   | `ALL_MO_DIARY__SESSION_SECRET` | 是 | 簽通行證與後台 session 的秘密，一串夠長的隨機字串，不能跟其他 App 相同 |
   | `ALL_MO_DIARY__ALLOWED_ORIGINS` | 是 | 網站的來源，跟第 1 步一樣 |
   | `ALL_MO_DIARY__FIRST_ADMIN_EMAIL` | 是 | 第一位管理員的 Google 帳號 |
   | `ALL_MO_DIARY__GITHUB_TOKEN` | 否 | 要從後台上傳字體時才需要：只對字體 repo 有寫入權限的 token |
   | `ALL_MO_DIARY__FONTS_REPO` | 否 | 同上：放字體檔 Release 的 repo（`擁有者/名稱`） |
   | `ALL_MO_DIARY__APP_REPO` | 否 | 放 App 安裝檔 Release 的 repo（`擁有者/名稱`）。設了之後，每天的檢查會告訴 App 最新版本（那一版的 Release 要有 `all-mo-diary-<版本號>.apk`）；後端每小時最多查一次 GitHub。沒設就不提示新版本 |

   其他選填的上限與逾時，見 `router-backend/apps/all_mo_diary/config.py`。部署後 `curl https://<後端網址>/ready`，全心日記要是 `loaded: true`。
4. **網站**：在 `all-mo-diary-web/js/config.js` 填後端網址（加上 `/all-mo-diary`）與第 1 步的用戶端 ID，照網站 README 部署到 GitHub Pages。用第一位管理員的帳號登入首頁，確認出現「管理後台」。
5. **App**：後端網址與用戶端 ID 寫在 `all-mo-diary-app/lib/core/env.dart`，改過的話照 App 的 README 重新打包。

---

## English

all-mo-diary (全心日記) is a one-entry-a-day diary app for Android. This repo is not deployed itself; it ties the three subsystems together with git submodules and holds two small tools for fonts and legal texts. Each subsystem's design and build steps are in its own README.

### Subsystems

| Subsystem | Repo | Deployed as |
|---|---|---|
| `all-mo-diary-app/` | [beethoreven/all-mo-diary-app](https://github.com/beethoreven/all-mo-diary-app) | Android APK, on that repo's GitHub Releases |
| `all-mo-diary-web/` | [all-mo-diary/all-mo-diary-web](https://github.com/all-mo-diary/all-mo-diary-web) | Website and admin console, GitHub Pages |
| `router-backend/` | [beethoreven/router-backend](https://github.com/beethoreven/router-backend) | Backend shared by several apps (Render); the all-mo-diary API is under `/all-mo-diary` |
| `all-mo-diary-playwright/` | [beethoreven/all-mo-diary-playwright](https://github.com/beethoreven/all-mo-diary-playwright) | Not deployed; end-to-end tests for the website, admin console and API, run locally |

### Tools

| File | Purpose |
|---|---|
| `tools/字體瘦身.command` | Shrinks a font to the commonly used characters (double-click, then drag the font file into the window), for the app's font list |
| `tools/sync_texts.sh` | Copies the app's built-in Terms of Use and Privacy Policy to the website, so both always carry the same text |

### Usage

**Getting all the code the first time:**
```bash
git clone --recurse-submodules https://github.com/beethoreven/all-mo-diary.git
```

**Already cloned, just fetching the submodules:**
```bash
git submodule update --init --recursive
```

**Moving a submodule to the latest version of its own repo:**
```bash
cd all-mo-diary-web
git pull origin main
cd ..
git add all-mo-diary-web
git commit -m "Update all-mo-diary-web submodule pointer"
```

The final `git add` and `git commit` can't be skipped: this repo records which commit each submodule is at, and without updating that pointer anyone who clones it still gets the old version.

### Setup Guide

The app, website, backend and Google sign-in each need the others' settings, so the steps are here:

1. **Google Cloud**: create a project and, under "APIs & Services → Credentials", an OAuth client of type "Web application". Under "Authorized JavaScript origins" enter the website's origin (`https://all-mo-diary.github.io`, domain only, no path). The app and the website both use this client ID.
2. **Database**: create a PostgreSQL database (for example Neon's free plan) in the same region as the backend. Tables are created when the backend first connects.
3. **Backend**: deploy as described in the `router-backend` README and add all-mo-diary's environment variables (all prefixed `ALL_MO_DIARY__`):

   | Variable | Required | Description |
   |---|---|---|
   | `ALL_MO_DIARY__DATABASE_URL` | Yes | The connection string from step 2 |
   | `ALL_MO_DIARY__GOOGLE_CLIENT_ID` | Yes | The client ID from step 1 |
   | `ALL_MO_DIARY__SESSION_SECRET` | Yes | Secret that signs app passes and console sessions; a long random string, different from every other app's |
   | `ALL_MO_DIARY__ALLOWED_ORIGINS` | Yes | The website's origin, as in step 1 |
   | `ALL_MO_DIARY__FIRST_ADMIN_EMAIL` | Yes | The first admin's Google account |
   | `ALL_MO_DIARY__GITHUB_TOKEN` | No | Needed only for font uploads from the console: a token with write access to the font repo only |
   | `ALL_MO_DIARY__FONTS_REPO` | No | Same: the repo whose Releases hold the font files (`owner/name`) |
   | `ALL_MO_DIARY__APP_REPO` | No | The repo whose Releases hold the app's APK (`owner/name`). When set, the daily check tells the app the newest version (its Release must carry `all-mo-diary-<version>.apk`); the backend asks GitHub at most once an hour. Unset: no new-version notice |

   Other optional limits and timeouts are in `router-backend/apps/all_mo_diary/config.py`. After deploying, `curl https://<backend address>/ready` should show all-mo-diary as `loaded: true`.
4. **Website**: in `all-mo-diary-web/js/config.js`, fill in the backend address (plus `/all-mo-diary`) and the client ID from step 1, then deploy to GitHub Pages as the website README describes. Sign in on the home page with the first admin's account and check that the console link appears.
5. **App**: the backend address and client ID are in `all-mo-diary-app/lib/core/env.dart`; if they change, rebuild as the app README describes.
