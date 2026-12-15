# Guru Nanak College, Dhanbad — CAS 2010 PBAS Online Portal

Official PBAS Proforma-cum-Application Web Form (Pages 1–9, excluding Pages 10–11 office use/CCR) for Promotion of Teachers under Career Advancement Scheme (CAS) 2010, Govt. of Jharkhand (`पत्रांक–05/वि01–87/2016–2083, दिनांक–15-12-2022`).

## Files Included
- `index.html` — Complete GitHub Pages web form (Part A, Part B Categories I–III, Part C, auto API calculator, draft auto-save, A4 print/PDF view, Admin Panel).
- `logo.jpeg` — Guru Nanak College, Dhanbad official logo.
- `google-apps-script/Code.gs` — Free backend script to save applications in **Google Sheets** and uploaded PDFs/certificates in **Google Drive**.

---

## Step 1: Google Sheet & Apps Script Setup (5 Minutes)
1. College ke Google account se ek naya **Google Sheet** banayein (e.g., `GNC CAS 2010 Applications`).
2. Upar menu me **Extensions → Apps Script** kholein.
3. Purana code hata kar `google-apps-script/Code.gs` ka pura code paste karein.
4. Line 17 par `ADMIN_PIN = 'GNC@2026'` ko apni pasand ke secret PIN se badal lein (agar chahein).
5. **Save** dabayein, upar dropdown se `setupSheet` select karein aur **Run** click karein (pehle baar permission allow karein).
   - Isse Sheet me 2 tabs ban jayenge: **`Applications`** aur **`Settings`**.
6. Ab right top par **Deploy → New deployment** click karein:
   - Type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
7. **Deploy** click karein aur jo **Web App URL** (`https://script.google.com/macros/s/.../exec`) mile use copy kar lein.

---

## Step 2: GitHub Pages par Host Karna (2 Minutes)
1. `index.html` kholein aur line me `DEFAULT_CONFIG` ke andar apna Web App URL paste karein:
   ```js
   const DEFAULT_CONFIG = {
     scriptUrl: "YAHAN_APNA_WEB_APP_URL_PASTE_KAREIN",
     enablePdfUpload: true,
     adminPin: "GNC@2026"
   };
   ```
2. GitHub par ek repository banayein (ya existing repo me folder banayein) aur `index.html` + `logo.jpeg` upload kar dein.
3. Repository **Settings → Pages → Source: Deploy from a branch (`main` / `root`) → Save**.
4. 1–2 minute me aapka portal live ho jayega (`https://<username>.github.io/<repo-name>/`).

---

## Step 3: PDF / Certificate Upload ON ya OFF Kaise Karein? (Sirf Admin ke liye)
Aapke paas **2 aasan tareeke** hain—kisi bhi teacher ko yeh control nahi dikhega:

1. **Google Sheet se (Sabse Aasan):**
   - Apni Google Sheet me **`Settings`** tab kholein.
   - `ENABLE_PDF_UPLOAD` ke samne **`TRUE`** likhenge toh saare upload boxes **ON** ho jayenge, **`FALSE`** likhenge toh saare upload boxes **OFF (hide)** ho jayenge—bina GitHub code edit kiye!
2. **Portal ke Admin Panel se:**
   - Form ke sabse neeche footer me **"Admin Controls"** link par click karein.
   - Apna **Admin PIN** (`GNC@2026`) dalein aur **PDF / Certificate Upload Toggle** ko ON ya OFF karke **Save** dabayein.
