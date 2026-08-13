# 🚀 Deployment Guide: Licensing Server on Render.com

Deploy your commercial licensing server and web portals to **Render.com** in 2 minutes.

---

## 📋 Files Included in Deployment Folder

```
licensing_server_deploy/
├── .env                (Neon PostgreSQL connection string)
├── render.yaml         (Render Blueprint config)
├── Procfile            (Process start command)
├── runtime.txt         (Python runtime version)
├── requirements.txt    (Dependencies)
├── start_server.py     (Main entry script)
├── server_app.py       (Web portal & licensing API engine)
├── static/
│   └── style.css       (Modern dark mode UI stylesheet)
└── templates/
    ├── user_portal.html (Buyer Portal)
    └── admin_panel.html (Admin Management Console)
```

---

## 🛠️ Step-by-Step Deployment Instructions

### Method A: Deploy via GitHub (Recommended)

1. Create a new Repository on GitHub (e.g. `fbmarket-licensing-server`).
2. Push the files inside `licensing_server_deploy` to your repository:
   ```bash
   git init
   git add .
   git commit -m "Deploy licensing server"
   git remote add origin https://github.com/YOUR_USERNAME/fbmarket-licensing-server.git
   git push -u origin main
   ```
3. Open [Render.com Dashboard](https://dashboard.render.com/) and click **"New +"** -> **"Web Service"**.
4. Connect your GitHub repository `fbmarket-licensing-server`.
5. Render will automatically detect `render.yaml` settings:
   - **Name**: `fbmarket-licensing-server`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python start_server.py`
6. Click **"Create Web Service"**.

---

### Method B: Manual Render Setup

If creating manually without GitHub Blueprint:
1. Create a **New Web Service** on Render.
2. Set Environment Variables:
   - `DATABASE_URL`: `postgresql://neondb_owner:npg_6AvNQLZIcq5k@ep-icy-lab-ay1wne3q-pooler.c-5.us-east-2.aws.neon.tech/neondb?sslmode=require`
   - `PORT`: `10000`
3. Set **Start Command**: `python start_server.py`.

---

## 🌐 Active Live URLs After Deployment

Once deployed, Render gives you a public HTTPS URL e.g. `https://fbmarket-licensing-server.onrender.com`:

- **Public Buyer Web Portal**: `https://fbmarket-licensing-server.onrender.com/`
- **Admin Management Console**: `https://fbmarket-licensing-server.onrender.com/admin`
- **Desktop EXE Verification API**: `https://fbmarket-licensing-server.onrender.com/api/verify_key`
