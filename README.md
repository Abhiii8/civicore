# CiviCore — E-Governance Platform

**CiviCore** is a full-stack e-governance platform designed to digitize and streamline public service delivery. It provides role-based workflows for **Citizens** (applying for services, uploading documents, tracking applications, downloading certificates, and filing complaints), **Officers** (reviewing applications, updating statuses, and resolving grievances), and **Administrators** (managing departments, services, users, analytics, and audit logs).

---

## Technology Stack

### Frontend (Mobile, Web & Desktop)
- **Framework:** Flutter (Material UI)
- **Language:** Dart (`^3.10.7`)
- **State Management:** `provider` (`^6.1.1`)
- **Networking & HTTP:** `dio` (`^5.4.0`), `http` (`^1.2.0`)
- **Local Storage:** `shared_preferences` (`^2.2.2`)
- **PDF Generation, Viewing & Printing:** `pdf` (`^3.10.7`), `printing` (`^5.12.0`), `pdfx` (`^2.9.2`)
- **Data Visualization:** `fl_chart` (`^0.66.0`)
- **QR Code Generation:** `qr_flutter` (`^4.1.0`)
- **File, Image & Media Handling:** `file_picker` (`^8.0.0`), `image_picker` (`^1.0.5`), `image` (`^4.1.7`), `flutter_svg` (`^2.0.10+1`), `path_provider` (`^2.1.1`)
- **Internationalization & Formatting:** `intl` (`^0.19.0`)
- **Linting & Testing:** `flutter_test`, `flutter_lints` (`^6.0.0`)

### Backend (REST API)
- **Language & Runtime:** PHP (Apache / XAMPP)
- **Architecture:** Custom REST API router (`backend/index.php`) with controller-based routing (`backend/controllers/`)
- **Authentication & Authorization:** Custom JWT (`HS256`) implementation (`backend/config/jwt.php`) with Role-Based Access Control middleware (`backend/middleware/auth.php`) for Citizen, Officer, and Admin roles
- **Database Access:** PHP Data Objects (PDO) (`backend/config/database.php`)

### Database
- **RDBMS:** MySQL / MariaDB
- **Schema & Migrations:** SQL scripts located in `database/` (`civicore.sql`, `sample_data.sql`, and incremental schema updates)

### Target Platforms
- Android, iOS, Web, Windows, macOS, and Linux (Flutter multi-platform)

---

## Project Structure

```text
civicore/
├── lib/                  # Flutter frontend (core, features, models, services, utils, widgets)
├── backend/              # PHP REST API (config, controllers, middleware, uploads, index.php)
├── database/             # MySQL schema and seed/migration SQL files
├── test/                 # Flutter unit and widget tests
├── android/ ios/ web/    # Platform-specific Flutter runners (plus windows/, macos/, linux/)
├── pubspec.yaml          # Flutter dependencies and metadata
└── PROJECT_DOCUMENTATION.md
```

---

## Getting Started

1. **Database Setup:** Import `database/civicore.sql` (and optionally `database/sample_data.sql`) into your MySQL/MariaDB instance, and configure credentials in `backend/config/database.php`.
2. **Backend Setup:** Host the `backend/` directory on Apache (e.g., XAMPP `htdocs/civicore/backend`) with `mod_rewrite` enabled.
3. **Frontend Setup:**
   ```bash
   flutter pub get
   flutter run
   ```
