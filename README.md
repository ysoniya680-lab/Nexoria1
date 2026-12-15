# Nexoria 🐾 — Pet Care, Verified Adoption, Rescue & Digital Collar QR Platform

**Nexoria** is a full-stack web application designed to solve real-world problems in pet adoption, animal welfare transparency, emergency street-animal rescue, pet nutrition/accessories shopping, and lost-pet recovery using scannable **Digital QR Collar ID Cards**.

- **Maintainer / Contact:** SONIYA YADAV
- **Email:** `ysoniya680@gmail.com`
- **24×7 Helpline / WhatsApp:** `+91 95548 76601` (`9554876601`)
- **UPI Payment Support:** `ysoniya680@okaxis`

---

## 🌟 Uniqueness of the Project

1. **Transparent Rescue Provenance & Government Verification (`pets.html`, `adopt.html`):**
   - Unlike generic adoption listings that only show a photo and breed, every pet in Nexoria includes full provenance metadata: **where the pet came from** (`shelter_name`, `rescue_origin`), **who rescued/transferred it** (`rescued_through`, `intake_channel`, `intake_date`), and **whether it is Government Verified** (`govt_verified`, `govt_authority` such as AWBI / Municipal Veterinary Dept / State Wildlife Registry, and `govt_reg_no`) along with health/microchip info.
   - Adopters can filter specifically by **Govt Verified** or **Not Govt Verified** and preview provenance before submitting an adoption inquiry.

2. **Offline-First & Web-Enabled Digital Collar QR Pet ID Tag Generator (`profile.html`, `pet-id.html`):**
   - Solves the real-life crisis of lost pets whose finders don't know the owner's contact or the pet's allergies/medical needs.
   - Generates **printable Wallet & Cutout Collar QR ID Cards** (`NX-TAG-XXXXXX`) locally via the `qrcode` library (no third-party QR API dependency).
   - Supports **Universal Phone QR (vCard 3.0)** that works **100% offline** on any Android/iPhone camera (even on mobile data or restricted campus Wi-Fi) with **1-tap Call**, **WhatsApp link**, **Allergies**, **Govt Reg No.**, and **Microchip ID**, plus an interactive **Web ID Card (`pet-id.html`)** with a **🚨 LOST Pet Alert banner** and **GPS Finder Location Alert**.

3. **24×7 Emergency Animal Accident & Rescue Module (`emergency.html`):**
   - Enables citizens to report injured/stray animals in seconds with **Browser GPS coordinates** (converted into a clickable Google Maps link), severity tagging, photo upload, MongoDB persistence, live public rescue feed, and instant **WhatsApp Helpline (`+91 95548 76601`)** escalation.

4. **End-to-End Automated Notifications Audit Log (`notify.js`, `admin.html`):**
   - Tracks Email (Nodemailer SMTP) and SMS (Twilio API or local DB fallback log) notifications on adoption submissions, status approvals/rejections, emergency dispatches, and QR tag scan alerts.

5. **Dual-Mode Architecture (1-Click Localhost + Vercel Serverless Ready):**
   - Frontend automatically detects environment (`http://<host>:4000` locally on ports `3000`/`5500` vs same-origin `/api/*` on Vercel) so the exact same codebase runs locally via `START_PET_PULSE.bat` and in production on Vercel + MongoDB Atlas.

---

## 💡 Benefits of the Project

- **For Pet Adopters:** Ensures ethical, traceable adoptions with clear shelter origin, rescuer accountability, vaccination/microchip visibility, and government registration transparency before bringing a pet home.
- **For Pet Parents:** Protects pets with scannable **Collar QR ID Cards** containing allergy/medical warnings, `Mark as LOST` alert mode, scan counters, and instant GPS finder alerts, plus convenient access to food, winter clothes, belts/harnesses, and grooming tools.
- **For Animal Rescuers & Citizens:** Reduces emergency response delay by capturing exact accident GPS coordinates, photos, and severity in one form with direct Call/WhatsApp rescue dispatch.
- **For Shelters & Admins (`admin.html`):** Centralizes adoption inquiry approvals, pet provenance management, store inventory, order fulfillment, emergency case tracking, and SMTP/SMS notification settings in one dashboard.

---

## 🛠️ Technologies Used

### Frontend
- **HTML5 & CSS3:** Responsive multi-page UI with Dark/Light mode toggle, custom warm-palette styling (`style.css`, `cart.css`), and print-ready Collar QR cutout sheets.
- **JavaScript (Vanilla ES6+):** Dynamic API consumption, search/category filtering, favorites (`localStorage`), cart & UPI deep-link (`upi://pay`), geolocation API, and JWT/session token handling (`script2.js`, `auth-nav.js`).
- **Bootstrap 5 (CDN):** Home page responsive hero carousel (`index.html`).

### Backend & Database
- **Node.js & Express 5 (`express`):** RESTful API server (`backend/server.js`) and Vercel serverless entry (`api/index.js`).
- **MongoDB & Mongoose (`mongoose`):** Cloud (MongoDB Atlas) and local (`mongodb://127.0.0.1:27017/petpulse`) NoSQL database with 9 schemas (`Product`, `Admin`, `User`, `Adoption`, `Notification`, `Order`, `Payment`, `Emergency`, `PetTag`) defined in `backend/models.js`.
- **Authentication & Security:** `bcrypt` password hashing, `express-session`, and HMAC-SHA256 signed Bearer tokens (`crypto`).
- **File Uploads:** `multer` (disk storage in `backend/public/uploads/` locally; memory/base64 Data URI in serverless environments).
- **QR Generation & Notifications:** `qrcode` (high-contrast PNG/SVG QR generation), `nodemailer` (Gmail/SMTP emails), and Twilio REST API support (`backend/notify.js`).

### Deployment & Tooling
- **Vercel (`vercel.json`):** Static CDN delivery + serverless API rewrites (`/api/*` -> `/api/index.js`, `/public/*` -> `/backend/public/*`).
- **Git & GitHub:** Version-controlled deployment pipeline.

---

## 📂 Project Modules & Pages

| Page / File | Purpose |
| :--- | :--- |
| `index.html` | Landing page with hero carousel, featured pets with Govt Verification badges, workflow guide, and care tips |
| `pets.html` | Browse 15 pets, search by breed/shelter/city/authority, filter by species or Govt Verified status, view provenance modal |
| `adopt.html` | Adoption inquiry form with live selected pet provenance preview, MongoDB save, Email/SMS log & WhatsApp confirmation |
| `petfood.html` | Pet nutrition catalog (dog, cat, bird, rabbit, hamster, turtle/fish food & treats) with search, sort, and cart |
| `accessories.html` | Pet clothes (sweaters, jackets), belts/harnesses/collars, grooming brushes/trimmers, beds, bowls & toys |
| `emergency.html` | 24×7 accident & stray rescue reporting with GPS attachment, photo upload, Helpline Call/WhatsApp & live rescue feed |
| `profile.html` | User dashboard with **My Adoptions & Orders**, **Digital Collar QR ID Generator**, and **Saved Favorites** |
| `pet-id.html` | Public mobile-first scanned Pet Collar ID card with LOST alert banner, 1-tap Call/WhatsApp, allergies & GPS finder alert |
| `cart.html` & `checkout.html` | Shopping cart, Cash on Delivery (COD), and Soniya Yadav UPI QR (`ysoniya680@okaxis`) checkout |
| `login.html` | User Sign In / Sign Up portal |
| `admin.html` | Protected Admin Panel for managing adoptions, pets/products provenance, orders, emergencies & notification settings |

---

## 🚀 Quick Start (Local Development)

### Prerequisites
- **Node.js** (v18+ recommended)
- **MongoDB** running locally (`mongodb://127.0.0.1:27017/petpulse`) or a **MongoDB Atlas** connection URI

### Option 1: 1-Click Windows Launch
1. Ensure MongoDB service is running.
2. Double-click **`START_PET_PULSE.bat`**.
3. Wait for Backend (`http://127.0.0.1:4000`) and Frontend (`http://localhost:3000`) to start — `http://localhost:3000/index.html` will open automatically.

### Option 2: Manual Terminal Launch
```bash
# 1. Install dependencies
npm install
npm --prefix backend install

# 2. Configure environment variables (copy backend/.env.example to backend/.env)
# Update MONGO_URI, SESSION_SECRET, ADMIN_USER, ADMIN_PASS as needed

# 3. Start Backend API (Port 4000)
node backend/server.js

# 4. In a second terminal, start Frontend Server (Port 3000)
node frontend-server.js
```
Open **http://localhost:3000/index.html** in your browser.

---

## ☁️ Deploying on Vercel

1. Import this GitHub repository in **Vercel** (`Root Directory`: `.` / repository root, `Framework Preset`: `Other`).
2. Add the following **Environment Variables** in Vercel Project Settings:
   - `MONGO_URI` — Your MongoDB Atlas connection string (`mongodb+srv://...`)
   - `SESSION_SECRET` — Random secret string for tokens/sessions
   - `ADMIN_USER` — Initial admin username
   - `ADMIN_PASS` — Initial admin password
   - *(Optional)* `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `ADMIN_EMAIL`, `ADMIN_PHONE`
3. Deploy — `vercel.json` automatically routes `/api/*` to `api/index.js` and `/public/*` to `backend/public/*`, seeding initial pets, foods, accessories, and provenance data into MongoDB Atlas on first API access.
