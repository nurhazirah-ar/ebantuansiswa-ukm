# eBantuanSiswa UKM

**A web platform that connects students in need with donors at Universiti Kebangsaan Malaysia (UKM).**
Final Year Project.

Students apply for assistance (basic necessities, learning materials, sports equipment) online.
Donors contribute cash through ToyyibPay or donate physical items. Administrators review
applications, manage distribution, and track everything through reports and statistics.

> The live demo is no longer hosted. Screenshots are included below.

---

## Screenshots

![eBantuanSiswa UKM homepage](https://raw.githubusercontent.com/nurhazirah-ar/Portfolio/main/assets/images/ebantuan-preview.jpg)

| Student application (4-step form) | Student dashboard and application status |
|---|---|
| ![Student application form](https://raw.githubusercontent.com/nurhazirah-ar/Portfolio/main/assets/images/student-application-form.png) | ![Student application status](https://raw.githubusercontent.com/nurhazirah-ar/Portfolio/main/assets/images/student-application-status.png) |

| Donation categories | Admin dashboard |
|---|---|
| ![Donation categories](https://raw.githubusercontent.com/nurhazirah-ar/Portfolio/main/assets/images/jenis-bantuan.jpg) | ![Admin dashboard](https://raw.githubusercontent.com/nurhazirah-ar/Portfolio/main/assets/images/admin-dashboard-main.png) |

---

## Key features

### 🎓 Students
- Multi-step application form: student details, family details, type of assistance, and supporting documents
- Browse assistance by category: basic necessities, stationery, learning equipment, sports
- Track application status and history
- Email notifications when an application is approved or rejected, and when items are distributed

### 💝 Donors
- **Cash donations** to the student fund through the **ToyyibPay** payment gateway
- **Item donations**: choose items from the catalogue, or submit a physical drop-off
- Downloadable **PDF receipts** and an **appreciation certificate**
- Donation history with proof of distribution to students, exportable to CSV
- Impact dashboard showing how donations were used

### 🛠️ Administrators
- Review and decide on student applications
- Manage distribution from start to completion, with uploaded proof
- Manage donors, the item catalogue and the cash fund target
- Statistics dashboards (applications, donations, inventory, distribution) with **Chart.js**
- Reports with CSV export

### 🤖 eBantu Bot
- AI chatbot powered by the **Google Gemini API** that answers user questions about the system in Malay
- Rate-limited, with the API key kept server-side

### 🔐 Security
- Role-based access control (student, donor, admin) through custom middleware
- Email verification, password reset and login rate limiting
- Secrets stored in environment variables only

---

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2, Laravel 12 |
| Frontend | Blade, Tailwind CSS, Alpine.js, Vite |
| Database | MySQL / SQLite |
| Payments | ToyyibPay |
| AI | Google Gemini API (gemini-2.5-flash) |
| PDF | barryvdh/laravel-dompdf |
| Charts and alerts | Chart.js, SweetAlert2 |
| Testing | Pest |

---

## Running locally

**Requirements:** PHP 8.2+, Composer, Node.js and npm

```bash
git clone https://github.com/nurhazirah-ar/ebantuansiswa-ukm.git
cd ebantuansiswa-ukm
composer setup
```

`composer setup` installs the dependencies, creates `.env`, generates the app key, runs the
migrations and builds the frontend.

Add these keys to `.env` to enable payments and the chatbot:

```env
GEMINI_API_KEY=
TOYYIBPAY_BASE_URL=https://dev.toyyibpay.com
TOYYIBPAY_SECRET_KEY=
TOYYIBPAY_CATEGORY_CODE=
```

Seed sample data and start the development server:

```bash
php artisan db:seed
composer dev
```

Then open http://localhost:8000.

### Running the tests

```bash
composer test
```

---

## Author

**Nurhazirah Abdul Rahman**
[Portfolio](https://nurhazirah-ar.github.io/Portfolio/) · [LinkedIn](www.linkedin.com/in/nurhazirah-abdul-rahman-060986202)
