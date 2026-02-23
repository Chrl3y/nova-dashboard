# Nova Dashboard — Deployment Guide
## Backend on Render.com + Frontend on GitHub Pages

---

## PART 1: Deploy Backend to Render

### Step 1: Create a GitHub repo for the backend

1. Go to **https://github.com/new**
2. Name it: `nova-dashboard-api`
3. Set it to **Private** (it will contain no secrets, but best practice)
4. Click **Create repository**

### Step 2: Push the backend code

Open a terminal in the `nova-backend` folder and run:

```bash
cd nova-backend
git init
git add .
git commit -m "Initial: Nova Dashboard API"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/nova-dashboard-api.git
git push -u origin main
```

### Step 3: Deploy on Render

1. Go to **https://dashboard.render.com**
2. Sign up / log in (use GitHub login for easiest setup)
3. Click **New** → **Web Service**
4. Connect your `nova-dashboard-api` GitHub repo
5. Configure:
   - **Name:** `nova-dashboard-api`
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free

6. Add **Environment Variables** (click "Advanced" → "Add Environment Variable"):

   | Key | Value |
   |-----|-------|
   | `METABASE_URL` | `https://reports.nova.helaplus.com` |
   | `METABASE_SITE_URL` | `https://reports.nova.helaplus.com` |
   | `METABASE_USERNAME` | `charleso@novamicrofinance.com` |
   | `METABASE_PASSWORD` | `Charleso123` |
   | `METABASE_SECRET` | `2f4ec1d2b324e8866a136dad2a4a3f8cd546fc370101b629604d32658f8afe8e` |
   | `NOVA_DB_ID` | `2` |
   | `PORT` | `3000` |
   | `CACHE_TTL_SECONDS` | `300` |

7. Click **Create Web Service**

8. Wait for deploy (2-3 minutes). You'll get a URL like:
   ```
   https://nova-dashboard-api.onrender.com
   ```

9. Test it:
   ```
   https://nova-dashboard-api.onrender.com/health
   ```
   Should return: `{"status":"ok"}`

---

## PART 2: Deploy Frontend to GitHub Pages

### Step 1: Create a GitHub repo for the frontend

1. Go to **https://github.com/new**
2. Name it: `nova-dashboard` (or any name you like)
3. Set it to **Public** (required for free GitHub Pages)
4. Click **Create repository**

### Step 2: Update the API URL

Open `index.html` and find this line near the top of the `<script>` section:

```javascript
const API_BASE='https://YOUR-RENDER-APP.onrender.com';
```

Replace `YOUR-RENDER-APP` with your actual Render app name. For example:

```javascript
const API_BASE='https://nova-dashboard-api.onrender.com';
```

### Step 3: Push the frontend code

```bash
cd nova-frontend
git init
git add .
git commit -m "Initial: Nova Dashboard"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/nova-dashboard.git
git push -u origin main
```

### Step 4: Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main**, Folder: **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes. Your dashboard will be live at:
   ```
   https://YOUR_USERNAME.github.io/nova-dashboard/
   ```

---

## PART 3: Share the Link

Your live dashboard URL will be:
```
https://YOUR_USERNAME.github.io/nova-dashboard/
```

Share this link with anyone — they'll see the live dashboard with real-time
data from your Metabase/MySQL database.

---

## Architecture

```
GitHub Pages (free)              Render.com (free)               Metabase (existing)
┌────────────────────┐          ┌─────────────────────┐         ┌─────────────────────────┐
│  index.html        │  ─API─▶  │  server.js (Express) │  ─SQL─▶ │reports.nova.helaplus.com│
│  (static HTML+JS)  │  calls   │  13 endpoints        │  via    │ MySQL DB ID: 2          │
│  Chart.js, CSS     │          │  Session caching     │  API    │ mifostenant-default     │
└────────────────────┘          └─────────────────────┘         └─────────────────────────┘
yourname.github.io              nova-dashboard-api.onrender.com    Already running
```

**Security:** Your Metabase credentials live ONLY in Render's environment
variables. The public HTML never sees them — it only calls the API endpoints.

---

## Troubleshooting

### Dashboard shows "Failed to load" on all sections
- Check the Render dashboard for errors (Render → your service → Logs)
- Verify environment variables are set correctly
- Test: visit `https://YOUR-RENDER-APP.onrender.com/api/nova/kpis?period=week`

### CORS errors in browser console
- The server.js already includes `cors()` middleware which allows all origins
- If you still see CORS errors, check the Render logs for the actual error

### Render service sleeping (free tier)
- Free Render services spin down after 15 minutes of inactivity
- First load after sleep takes ~30 seconds (cold start)
- To keep it alive, use a free cron service like UptimeRobot to ping `/health` every 14 minutes

### Data not updating
- Dashboard auto-refreshes every 5 minutes
- Metabase session cache is 5 minutes (CACHE_TTL_SECONDS=300)
- Click Refresh button to force reload

---

## Updating the Dashboard

### To update frontend (HTML/CSS/charts):
1. Edit `index.html` locally
2. `git add . && git commit -m "update" && git push`
3. GitHub Pages auto-deploys in ~1 minute

### To update backend (SQL queries/endpoints):
1. Edit `server.js` locally
2. `git add . && git commit -m "update" && git push`
3. Render auto-deploys in ~2 minutes

### To update locally too:
Copy the same files to:
- `C:\Users\Admin\Downloads\PERFORMANCE DASHBOARD\nova-dashboard\dashboard-backend\server.js`
- `C:\Users\Admin\Downloads\PERFORMANCE DASHBOARD\nova-dashboard\`
