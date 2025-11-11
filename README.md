
# 💎 Shreeji Cam – Full-Stack Dashboard System

A complete full-stack dashboard for **company management, analytics, and automatic PDF/email reports**.  
Built using **React + Node.js + MySQL**, deployable on **Vercel + Render**.

## 🚀 Features
- Login & Role-Based Access (Admin/User)
- Real-time Dashboard with Charts (Recharts)
- CSV / XLSX / PDF Export
- Automated Weekly Email Reports (Nodemailer + Puppeteer + Cron)
- Company / Challan / Bill Management
- MySQL + Sequelize ORM
- Responsive Tailwind UI
- Cloud Deployment Ready (Render + Vercel)

## ⚙️ Setup Instructions

### Backend
```bash
cd backend
cp .env.example .env
npm install
node seed.js
npm run dev
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```
Then open → [http://localhost:5173](http://localhost:5173)

Admin login:
```
email: admin@shreeji.com
password: admin123
```

## ☁️ Deployment

### Backend → Render
- Root Directory: `backend`
- Build Command: `npm install`
- Start Command: `npm run start`

### Frontend → Vercel
- Root Directory: `frontend`
- Build Command: `npm run build`
- Output Directory: `dist`
- Env Var: `VITE_API_URL=https://shreejicam-backend.onrender.com`

## 🕒 Weekly Report (Cron Job)
Render Cron Job:
```
0 9 * * 1
curl https://shreejicam-backend.onrender.com/api/report/send
```
Runs every Monday 9 AM IST and emails dashboard PDF.

## 👨‍💻 Developed by **Shreeji Cam**
> Your Design Is Our Goodwill 💎
