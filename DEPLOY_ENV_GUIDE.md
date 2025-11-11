
# ⚙️ Environment Variable Sheet (Render + Vercel)

## 🟣 Backend (Render)
| Variable | Example |
|-----------|----------|
| PORT | 5000 |
| DB_HOST | your-db-host |
| DB_USER | root |
| DB_PASS | yourpassword |
| DB_NAME | shreejicam |
| JWT_SECRET | supersecret |
| FRONTEND_URL | https://shreejicam-frontend.vercel.app |
| SMTP_HOST | smtp.gmail.com |
| SMTP_PORT | 465 |
| SMTP_SECURE | true |
| SMTP_USER | youraddress@gmail.com |
| SMTP_PASS | your_app_password |
| REPORT_TO | owner@company.com,manager@company.com |

## 🔵 Frontend (Vercel)
| Variable | Example |
|-----------|----------|
| VITE_API_URL | https://shreejicam-backend.onrender.com |

## 🕒 Cron Job (Render)
```
0 9 * * 1
curl https://shreejicam-backend.onrender.com/api/report/send
```
Runs every Monday 09:00 IST.
