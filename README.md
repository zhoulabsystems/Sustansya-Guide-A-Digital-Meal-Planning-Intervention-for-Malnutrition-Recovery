# 🌿 Sustansya Guide

**A Digital Meal-Planning Intervention for Malnutrition Recovery**  
Developed for Bicol Region communities · Nursing Group 6

---

## 🌐 Live Website

Your site will be live at:  
`https://<your-github-username>.github.io/sustansya-guide/`

---

## 📋 Features

- **Nutritional Needs Calculator** — Computes daily calorie, protein, carb, and fat targets using the Mifflin-St Jeor formula with a 500 kcal recovery surplus
- **Local Food Selector** — 40+ Bicolano foods with macro data
- **7-Day Meal Plan Generator** — Auto-generates meals from selected foods
- **Weekly Intake Tracker** — Log daily intake for each of 4 weeks; data persists via localStorage
- **Monthly Summary** — Aggregated averages, per-week breakdown, all-days log table
- **CSV Export** — Download monthly log as a spreadsheet-ready file

---

## 🚀 How to Deploy on GitHub Pages

### Step 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click **+** → **New repository**
3. Name it: `sustansya-guide`
4. Set it to **Public**
5. Leave "Add a README" unchecked (you already have one)
6. Click **Create repository**

### Step 2 — Upload the Files

**Option A — GitHub Web Interface (easiest)**
1. On your new repo page, click **uploading an existing file**
2. Drag and drop ALL files in this folder: `index.html`, `README.md`, `.nojekyll`
3. Write a commit message: `Initial upload`
4. Click **Commit changes**

**Option B — Git Command Line**
```bash
git init
git add .
git commit -m "Initial upload"
git branch -M main
git remote add origin https://github.com/<your-username>/sustansya-guide.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings** tab
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Choose branch: `main` · folder: `/ (root)`
5. Click **Save**
6. Wait 1–3 minutes, then visit: `https://<your-username>.github.io/sustansya-guide/`

---

## 📁 File Structure

```
sustansya-guide/
├── index.html      ← The entire app (self-contained, no dependencies to install)
├── .nojekyll       ← Tells GitHub Pages not to process with Jekyll
└── README.md       ← This file
```

The app is fully self-contained in `index.html`. No server, no database, no build step required.

---

## 💾 Data Storage

All patient logs are saved in the browser's **localStorage**. This means:
- Data persists across browser sessions on the same device
- Data is private to each device (not synced to the cloud)
- Users can export their monthly log to CSV for record-keeping

---

## ⚠️ Disclaimer

This tool is for **nutritional guidance only** and does not replace medical diagnosis or clinical advice. Please consult a licensed healthcare professional for clinical decisions.

---

*Developed by Benjamin, Guan, Pilapil & Altare · Bicol Region, Philippines*
