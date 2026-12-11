<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=auto&height=160&section=header&text=Yujin%20Kim&fontSize=60" />
</div>

# Hi, I'm Yujin Kim 👋

**Full-Stack Developer based in Toronto, ON**  
I build production web applications and internal business tools that solve real operational problems in **accounting** and **education** — using TypeScript, React, Node.js, PostgreSQL, and third-party APIs (QuickBooks).

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ykimcode/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ykim.code@gmail.com)

---

## 💡 Featured Production Work


### 1. Internal Accounting & Operations Platform — QuickBooks Integration *(In Production · Private Repo)*
> Full-stack internal system built and maintained in my current Bookkeeper role to automate QuickBooks workflows, price auditing, and operational reporting.

- **Problem:** Daily accounting and purchasing workflows required repetitive manual checks across QuickBooks records — including price/tax discrepancies on vendor bills, bilingual SKU lookup, and payment/price trend tracking.
- **What I Built:**
  - **QuickBooks Online API v3 & Sync Engine:** Implemented OAuth 2.0 authentication with automated access-token refresh and encrypted refresh-token storage. Built a scheduled sync pipeline (hourly 1-year incremental sync + manual 5-year full sync) across 8 QBO entities (`Item`, `Bill`, `VendorCredit`, `Invoice`, `SalesReceipt`, `Payment`, `Vendor`, `TaxCode`) into a normalized 18-table SQLite database.
  - **Bill Discrepancy Detection & Sparse Updates:** Automated detection of unit-price, description, and tax mismatches between vendor bills and catalog items, supporting one-click bulk cost updates via QBO sparse updates with a local price-change audit log (`price_edits`).
  - **Bilingual Search & Analytics Reporting:** Built unified Korean/English normalized item/SKU search, partner transaction history, operational calendars, and automated reports for payment cycle patterns (mean/median days to pay), vendor price trends, produce price volatility, and 30+ day overdue/inactive accounts.
  - **Zero-Trust Self-Hosted Deployment:** Containerized the app, sync scheduler, and tunnel via **Docker Compose** and secured internal access with **Cloudflare Tunnel** and **Cloudflare Access**.
- **Stack:** `Next.js 14 (App Router)` `React 18` `TypeScript` `SQLite (better-sqlite3)` `QuickBooks Online API v3` `OAuth 2.0` `Docker Compose` `Cloudflare Tunnel & Access`

*Repository is private due to company financial data security. Happy to walk through the architecture, schema design, and sync pipeline in an interview.*

---

### 2. TBC Student Manager — Education Operations Platform *(In Production)*
> Full-stack web application actively used day-to-day by admins and staff at an education consulting agency.

<p align="center">
  <img src="student_management/Dashboard.png" width="750" alt="TBC Student Manager Dashboard" />
</p>

- **Problem:** Student onboarding, program tracking, and document handling were scattered across manual workflows, reducing visibility and causing avoidable errors.
- **What I Built:**
  - Designed and implemented full-stack operations workflows and relational schemas using **PostgreSQL** and **Drizzle ORM**.
  - Implemented authentication and role-based access control (RBAC) with **Supabase Auth** and **Express.js**.
  - Integrated **AWS S3** for secure cloud file storage and automated deployments via **Fly.io** and **GitHub Actions**.
- **Stack:** `TypeScript` `React` `Vite` `Tailwind CSS` `Node.js` `Express.js` `PostgreSQL` `Drizzle ORM` `Supabase Auth` `AWS S3` `Fly.io` `GitHub Actions`

*Note: All data shown in the screenshot is sample/test data for demonstration purposes.*

---

## 📂 Academic Project

### Seneca Community ([Repository](https://github.com/ykim7/Grad_project_team2))
<p align="center">
  <img src="project/gradP.png" width="600" alt="Seneca Community" />
</p>

Team capstone platform at Seneca College integrating student collaboration, academic resources, and real-time communication.  
**Stack:** `React` `Express.js` `MySQL` `MongoDB` `Mongoose` `Tailwind CSS` `Redux` `Vercel`

---

## 💻 Core Tech Stack

- **Languages:** TypeScript, JavaScript, SQL, Python
- **Frontend:** React, Next.js, Vite, Tailwind CSS
- **Backend & APIs:** Node.js, Express.js, REST APIs, OAuth 2.0, QuickBooks Online API
- **Database:** PostgreSQL, SQLite (better-sqlite3), Drizzle ORM, Supabase, MySQL, MongoDB
- **Infrastructure & Security:** Docker Compose, AWS S3, Fly.io, Cloudflare Tunnel / Access, GitHub Actions, Git

---
## 🎓 Background & Outside of Code

- **Education:** **Korea University** (B.Sc. in Biomedical Science) · **Seneca College** (Computer Programming & Analysis)
- With a background in **bookkeeping** and **math tutoring**, I enjoy breaking down complex business or technical logic and turning it into clear, reliable software.
- Outside of coding, I love logic puzzles (Fill-A-Pix, Sudoku, Rummikub) and singing acoustic harmonies with friends.

<div align="center">
  <img src="img/fillAPix.png" alt="Fill-A-Pix" height="160px" />
  <img src="img/Rummikub.jpeg" alt="Rummikub" height="160px" />
  <img src="img/sing.png" alt="singing" height="160px" />
</div>
