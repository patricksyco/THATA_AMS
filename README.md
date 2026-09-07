# THATA_AMS
Thata asset management system
# 📦 Thata Asset Management System (AMS)

A full-stack, production-ready Asset Management System for **Thata** built with:

- **Frontend:** React 18 + Vite + Material UI (MUI v5)
- **Backend:** Node.js + Express.js
- **Database:** MySQL 8
- **Auth:** JWT (Access + Refresh Token) with Role-Based Access Control

---

## 📁 Project Structure

```
thata-ams/
├── backend/                    # Node.js + Express API
│   ├── src/
│   │   ├── app.js              # Entry point
│   │   ├── config/db.js        # MySQL connection pool
│   │   ├── middleware/
│   │   │   ├── auth.js         # JWT authentication
│   │   │   ├── rbac.js         # Role-based access control
│   │   │   └── upload.js       # Multer image uploads
│   │   ├── controllers/        # Business logic
│   │   │   ├── auth.controller.js
│   │   │   ├── assets.controller.js
│   │   │   ├── receipts.controller.js
│   │   │   ├── allocations.controller.js
│   │   │   ├── users.controller.js
│   │   │   ├── dashboard.controller.js
│   │   │   └── activity.controller.js
│   │   ├── routes/             # Express routers
│   │   └── scripts/seed.js     # Database seeder
│   ├── uploads/                # Uploaded images (auto-created)
│   ├── .env.example
│   └── package.json
│
├── frontend/                   # React + Vite
│   ├── src/
│   │   ├── main.jsx            # App entry + router
│   │   ├── theme.js            # MUI theme (Thata brand)
│   │   ├── api/client.js       # Axios + refresh-token interceptor
│   │   ├── contexts/AuthContext.jsx
│   │   ├── components/
│   │   │   ├── layout/Layout.jsx   # Sidebar + TopBar
│   │   │   └── ProtectedRoute.jsx
│   │   └── pages/
│   │       ├── Login.jsx
│   │       ├── Dashboard.jsx
│   │       ├── Assets.jsx
│   │       ├── Receipts.jsx
│   │       ├── Allocations.jsx
│   │       ├── Users.jsx
│   │       ├── ActivityLog.jsx
│   │       └── ProfilePages.jsx
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── database/schema.sql         # Full DB schema with tables & seed comments
└── package.json                # Root convenience scripts
```

---

## ⚙️ Prerequisites

| Tool         | Minimum Version | Check Command     |
|--------------|-----------------|-------------------|
| Node.js      | 18.x            | `node -v`         |
| npm          | 9.x             | `npm -v`          |
| MySQL Server | 8.0             | `mysql --version` |

---

## 🚀 Quick Setup (Step-by-Step)

### Step 1 — Clone / Extract the project

```bash
unzip thata-ams.zip
cd thata-ams
```

### Step 2 — Create the MySQL database

```bash
mysql -u root -p
```

Then inside MySQL shell:

```sql
CREATE DATABASE thata_ams CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;
```

Import the schema:

```bash
mysql -u root -p thata_ams < database/schema.sql
```

### Step 3 — Configure the backend environment

```bash
cd backend
cp .env.example .env
```

Edit `.env` with your values:

```env
PORT=5000
NODE_ENV=development

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password_here
DB_NAME=thata_ams

JWT_SECRET=replace_with_a_long_random_secret_min_32_chars
JWT_EXPIRES_IN=15m
JWT_REFRESH_SECRET=replace_with_another_long_random_secret
JWT_REFRESH_EXPIRES_IN=7d

CLIENT_URL=http://localhost:5173
```

> 💡 **Tip:** Generate secrets with: `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`

### Step 4 — Install dependencies

From the **project root**:

```bash
npm install               # installs concurrently
npm run install:all       # installs backend + frontend deps
```

Or manually:

```bash
cd backend && npm install
cd ../frontend && npm install
```

### Step 5 — Seed the database (create default users)

```bash
cd backend
npm run seed
```

This creates 4 default users with password **`Admin@1234`**:

| Role          | Email                       | Password    |
|---------------|-----------------------------|-------------|
| Super Admin   | superadmin@gmail.com        | Admin*1234  |
| Admin         | admin@gmail.com             | Admin*1234  |
| Receptionist  | receptionist@gmail.com      | Admin*1234  |
| Viewer        | viewer@gmail.com            | Admin*1234  |

### Step 6 — Run the application

From the project root (runs both servers):

```bash
npm run dev
```

Or start separately in two terminals:

```bash
# Terminal 1 — Backend API
cd backend && npm run dev

# Terminal 2 — Frontend
cd frontend && npm run dev
```

### Step 7 — Open in browser

```
http://localhost:5173
```

---

## 👥 User Roles & Permissions

| Permission              | Viewer | Receptionist | Admin | Super Admin |
|-------------------------|--------|--------------|-------|-------------|
| View Dashboard          | ✅     | ✅           | ✅    | ✅          |
| View Assets             | ✅     | ✅           | ✅    | ✅          |
| Add / Edit Assets       | ❌     | ✅           | ✅    | ✅          |
| Delete Assets           | ❌     | ❌           | ✅    | ✅          |
| Record Stock Receipts   | ❌     | ✅           | ✅    | ✅          |
| Reverse Receipts        | ❌     | ❌           | ✅    | ✅          |
| Create Allocations      | ❌     | ✅           | ✅    | ✅          |
| Return Allocations      | ❌     | ✅           | ✅    | ✅          |
| Delete Allocations      | ❌     | ❌           | ✅    | ✅          |
| View Users              | ❌     | ❌           | ✅    | ✅          |
| Edit Users              | ❌     | ❌           | ✅    | ✅          |
| Create / Delete Users   | ❌     | ❌           | ❌    | ✅          |
| View Activity Log       | ❌     | ❌           | ✅    | ✅          |

---

## 🌐 API Endpoints Reference

### Auth
| Method | Endpoint                | Access     |
|--------|-------------------------|------------|
| POST   | /api/auth/login         | Public     |
| POST   | /api/auth/refresh       | Public     |
| POST   | /api/auth/logout        | Auth       |
| GET    | /api/auth/me            | Auth       |
| PUT    | /api/auth/change-password | Auth     |

### Assets (Item Catalogue)
| Method | Endpoint                | Access           |
|--------|-------------------------|------------------|
| GET    | /api/assets             | All              |
| GET    | /api/assets/:id         | All              |
| POST   | /api/assets             | Receptionist+    |
| PUT    | /api/assets/:id         | Receptionist+    |
| DELETE | /api/assets/:id         | Admin+           |

### Stock Receipts
| Method | Endpoint                | Access           |
|--------|-------------------------|------------------|
| GET    | /api/receipts           | All              |
| POST   | /api/receipts           | Receptionist+    |
| DELETE | /api/receipts/:id       | Admin+           |

### Allocations
| Method | Endpoint                    | Access           |
|--------|-----------------------------|------------------|
| GET    | /api/allocations            | All              |
| GET    | /api/allocations/:id        | All              |
| POST   | /api/allocations            | Receptionist+    |
| PUT    | /api/allocations/:id        | Receptionist+    |
| POST   | /api/allocations/:id/return | Receptionist+    |
| DELETE | /api/allocations/:id        | Admin+           |

### Users
| Method | Endpoint                        | Access      |
|--------|---------------------------------|-------------|
| GET    | /api/users                      | Admin+      |
| GET    | /api/users/:id                  | Admin+      |
| POST   | /api/users                      | Super Admin |
| PUT    | /api/users/:id                  | Admin+      |
| PUT    | /api/users/:id/reset-password   | Admin+      |
| DELETE | /api/users/:id                  | Super Admin |

### Dashboard & Logs
| Method | Endpoint          | Access  |
|--------|-------------------|---------|
| GET    | /api/dashboard    | All     |
| GET    | /api/activity     | Admin+  |

---

## 🔑 Core Features

### 📊 Inventory Tracking Logic
- **Receive stock** → `total_received` and `in_store` both increase
- **Allocate items** → `in_store` decreases, `total_allocated` increases
- **Return items** → `in_store` increases, `total_allocated` decreases
- The system prevents over-allocation (checks `in_store < requested`)

### 📋 Allocation Records Include:
- Item + quantity
- Allocation type: Individual / Department / Room
- Person: Title, Full Name, Phone, Appointment/Role
- Department and Room/Office location
- Allocated by (user) and date

### 🔐 JWT Authentication
- Short-lived **access tokens** (15 min)
- **Refresh tokens** (7 days) stored in MySQL
- Automatic token refresh on 401 responses (frontend interceptor)
- Token rotation on refresh (old token invalidated)

### 📁 Image Uploads
- Item images stored in `backend/uploads/`
- Max 5 MB, images only (jpg, png, gif, webp)
- Served as static files via `/uploads/filename`

---

## 🛠️ Production Deployment

### Build the frontend:
```bash
npm run build:frontend
# Output: frontend/dist/
```

### Serve with Nginx example:
```nginx
server {
    listen 80;
    server_name your-domain.com;

    root /var/www/thata-ams/frontend/dist;
    index index.html;

    # Frontend SPA
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Backend API proxy
    location /api {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Uploaded files
    location /uploads {
        proxy_pass http://localhost:5000;
    }
}
```

### Run backend with PM2:
```bash
npm install -g pm2
cd backend
pm2 start src/app.js --name thata-ams-api
pm2 save
pm2 startup
```

---

## 🔒 Security Checklist (before production)

- [ ] Change all `.env` secrets (JWT_SECRET, JWT_REFRESH_SECRET)
- [ ] Change all default user passwords
- [ ] Set `NODE_ENV=production`
- [ ] Use a dedicated MySQL user (not root)
- [ ] Enable HTTPS with Let's Encrypt
- [ ] Set proper `CLIENT_URL` in `.env`
- [ ] Review CORS settings in `backend/src/app.js`

---

## 📞 Support

For questions about deployment or customization, refer to:
- [Express.js Docs](https://expressjs.com/)
- [MUI v5 Docs](https://mui.com/material-ui/)
- [React Router v6 Docs](https://reactrouter.com/en/main)
- [Vite Docs](https://vitejs.dev/)

---

## 🆕 Version 3 Changes

### 1. Serial Number / Barcode moved to Stock Receipts
- **Assets** (item catalogue) no longer has serial number or barcode fields
- **Stock Receipts** now capture `serial_number` and `barcode` per delivery batch
- Serial numbers entered at receipt time are the only valid serials for allocation

### 2. Strong Password Policy (Frontend + Backend)
All password fields now enforce:
- Minimum **8 characters**
- At least **one uppercase** letter (A–Z)
- At least **one lowercase** letter (a–z)
- At least **one number** (0–9)
- At least **one special character** (`@`, `#`, `$`, `!`, etc.)

A live **strength meter** with rule-by-rule checklist appears while typing.
Default demo password `Admin@1234` satisfies all rules.

### 3. Serial Number Search for Allocations & Returns
- **New Allocation**: user types/scans a serial number → system looks up the item from stock receipts → auto-fills item name, category, in-store count. No item dropdown.
- **Return Items**: dedicated "Return Item" button opens a dialog where user searches by serial number → finds the active allocation → records partial or full return.
- Prevents serial number mismatches: a serial that is already actively allocated cannot be re-allocated.

### 4. "Returned By" Fields
When recording a return, three new fields capture who physically handed back the item:
- **Returned By Title** (Mr / Mrs / Lt / Capt / etc.)
- **Returned By Full Name** *(required)*
- **Returned By Phone**
- **Returned By Appointment / Role**

These appear in the allocations table and the View dialog, and are included in CSV export.

### 5. Timezone: UTC+2 (Africa/Kigali / GMT+2 Harare-Pretoria)
- **MySQL** pool uses `timezone: '+02:00'` and sets `SET time_zone='+02:00'` on each connection
- **Node.js** process sets `process.env.TZ = 'Africa/Kigali'` at startup
- **Frontend** date displays use `timeZone: 'Africa/Kigali'` in all `toLocaleString` calls
- All `DEFAULT CURRENT_TIMESTAMP` values in the database now record in UTC+2

### MySQL Timezone Setup (Recommended)
Add to your `my.cnf` / `my.ini`:
```ini
[mysqld]
default-time-zone = '+02:00'
```
Then restart MySQL. Or run once per session:
```sql
SET GLOBAL time_zone = '+02:00';
```
