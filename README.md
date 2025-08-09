# JobSearch Pro — Full‑Stack (React + Tailwind + Express + PostgreSQL/Prisma)

A professional job search platform with:
- React + Vite + Tailwind (frontend)
- Express.js + Prisma + PostgreSQL (backend) — works great with Supabase
- JWT auth (candidate/employer), job posting, applications with CV upload
- Local or Supabase storage for CV files
- Docker Compose for local dev
- Ready for deployment: Vercel (frontend) + Railway/Render/Supabase (backend+DB)

## Quick Start (Local Dev)

### 1) Prereqs
- Node 18+ and npm
- Docker (optional but recommended)
- A PostgreSQL database (Docker or Supabase)

### 2) Using Docker Compose (DB only)
```bash
docker compose up -d
# default DB URL from .env example -> postgres://postgres:postgres@localhost:5432/jobsearch
```

### 3) Backend
```bash
cd api
cp .env.example .env
npm install
npx prisma migrate dev --name init
npm run dev # http://localhost:4000
```

### 4) Frontend
```bash
cd app
cp .env.example .env
npm install
npm run dev # http://localhost:5173
```

Login/Register, then as employer you can post jobs, and candidates can apply with CV upload.

---

## Deploy

### Frontend → Vercel
1. Create a new Vercel project from the `app` folder.
2. Set Environment Variable `VITE_API_URL` to your backend URL.
3. Build Command: `npm run build`, Output: `dist`

### Backend → Railway/Render/Fly
- Deploy the `api` folder as a Node service.
- Add envs from `.env.example` (DATABASE_URL, JWT_SECRET, STORAGE_PROVIDER, SUPABASE_* if used).
- Connect to a managed Postgres (Railway/Render) or Supabase.
- Run migration once: `npx prisma migrate deploy`

### Database → Supabase (Optional but Recommended)
- Create a new Supabase project and copy the Postgres connection string to `DATABASE_URL`.
- If you want CVs to go to Supabase Storage, set:
  - `STORAGE_PROVIDER=supabase`
  - `SUPABASE_URL=...`
  - `SUPABASE_SERVICE_ROLE=...` (Service role key)
  - `SUPABASE_BUCKET=cv` (create a public or private bucket named `cv`).

---

## Monorepo Structure

```
jobsearch-pro/
  app/                # React + Tailwind (Vite)
  api/                # Express + Prisma (Postgres)
  docker-compose.yml  # Local Postgres
  README.md
```

---

## API Summary

- `POST /auth/register {name,email,password,role}` role in ['candidate','employer']
- `POST /auth/login {email,password}` → `{token, user}`

- `GET /jobs?search&location&type&mode&minSalary&sort=newest|salary_desc`
- `GET /jobs/:id`
- `POST /jobs` (auth: employer/admin) body like job form in frontend
- `POST /jobs/:id/apply` with multipart form-data: fields `name,email,phone`, file `cv` (or text `cvUrl`)

Auth: send `Authorization: Bearer <token>` on protected routes.


---

## 🚀 Production Deploy (Vercel + Render/Supabase)

### Backend (Render)
1. Fork repo to GitHub/GitLab.
2. On **Render**, create a new Web Service from this repo, rootDir **api**.
3. Set env vars:
   - `DATABASE_URL` = Postgres connection (Render or Supabase)
   - `JWT_SECRET` = random strong secret
   - `STORAGE_PROVIDER` = `supabase` (recommended in prod) or `local`
   - `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE`, `SUPABASE_BUCKET=cv` (when using Supabase Storage)
   - `PUBLIC_BASE_URL` = your API base URL (Render service URL)
4. First deploy will run `prisma migrate deploy`. To create an admin:
   - Add temporarily these envs → `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `SEED_ADMIN_NAME`
   - Open a one-off shell or run the command once: `npm run seed:admin`
   - Remove those SEED_* envs after.

> Alternative: **Railway** — create a service from `api/`, attach Postgres plugin, set the same envs. Image builds from `api/Dockerfile`.

### Frontend (Vercel)
1. Import project in Vercel, set **root directory** to `app/`.
2. Set env: `VITE_API_URL=https://<your-api-on-render>`
3. Build Command: `npm run build` • Output: `dist`
4. Deploy → domain sẽ là `https://<your-app>.vercel.app`.

### Notes
- File upload in production should use **Supabase Storage**. With `local` storage, many hosts have ephemeral disk.
- DB migrations are executed at container start via `npx prisma migrate deploy`.
- Admin dashboard: login as admin (created by seed), then click **Admin** in header.


## 🚀 One-shot Deploy (khuyến nghị)

### Phương án A — Frontend: Vercel | Backend: Render (free tier)

1) **Fork** repo này lên GitHub của bạn, đặt tên ví dụ `jobsearch-pro`.
2) **Backend (Render)**
   - Đăng nhập Render → *New* → *From Repo* → chọn repo.
   - Render tự đọc `render.yaml` ở thư mục gốc → tạo service **jobsearch-api**.
   - Thêm biến môi trường: `DATABASE_URL`, `JWT_SECRET`.
   - Sau khi service **Live**, vào **Shell** chạy một lần:
     ```bash
     cd api
     npx prisma migrate deploy
     node prisma/seed.js  # tạo admin mặc định: admin@example.com / admin12345
     ```

3) **Frontend (Vercel)**
   - Tạo Project mới từ thư mục `app/` (monorepo).
   - *Build Command*: `npm run build` ; *Output*: `dist`
   - Thêm ENV: `VITE_API_URL=https://<render-api-domain>`
   - Deploy → có URL dạng `https://jobsearch-app.vercel.app`.

> Lưu ý bảo mật: đổi ngay admin mặc định trong production.

### Phương án B — Railway (cả API + Postgres)
- Tạo **Postgres** trong Railway → copy `DATABASE_URL`.
- Tạo **Service** từ thư mục `api/`. Env: `DATABASE_URL`, `JWT_SECRET`.
- *Deploy Logs* xong thì chạy:
  ```bash
  npx prisma migrate deploy
  node prisma/seed.js
  ```
- Frontend vẫn deploy Vercel như trên.

### ENV Bổ sung (tuỳ chọn Supabase Storage)
- `STORAGE_PROVIDER=supabase`
- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE`, `SUPABASE_BUCKET=cv`

---
### Tài khoản admin mặc định (sau khi seed)
- Email: `admin@example.com`
- Mật khẩu: `admin12345`
Bạn có thể đặt giá trị khác qua ENV `SEED_ADMIN_EMAIL`/`SEED_ADMIN_PASSWORD` trước khi chạy seed.
