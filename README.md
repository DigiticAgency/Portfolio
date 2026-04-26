# Muhammad Shahbaz — Portfolio Website

A high-end, modern portfolio for a professional Graphic Designer & WordPress Developer.

---

## 🚀 HOW TO GO LIVE (Step-by-Step)

### STEP 1 — Activate Your Contact Form (2 minutes)

Messages from your website will land directly in your email inbox via **Web3Forms** (free, no account needed beyond email verification).

1. Go to **[https://web3forms.com](https://web3forms.com)**
2. Enter **your email address** → click **"Create Access Key"**
3. Check your inbox and **verify your email**
4. Copy the Access Key (looks like: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)
5. Open `index.html` and find this line:
   ```html
   <input type="hidden" name="access_key" value="YOUR_WEB3FORMS_ACCESS_KEY" id="accessKey"/>
   ```
6. Replace `YOUR_WEB3FORMS_ACCESS_KEY` with your actual key
7. Save the file

✅ Done! Form submissions will now arrive in your inbox instantly.

---

### STEP 2 — Push to GitHub

1. **Create a GitHub account** at [github.com](https://github.com) (if you don't have one)
2. Click **"New repository"**
3. Name it: `portfolio` (or anything you like)
4. Keep it **Public**, click **"Create repository"**
5. Open your terminal/command prompt in the project folder and run:

```bash
git init
git add .
git commit -m "Initial portfolio launch"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```

> Replace `YOUR_USERNAME` with your actual GitHub username

---

### STEP 3 — Deploy on Vercel (Free)

1. Go to **[vercel.com](https://vercel.com)** → Sign up with your GitHub account
2. Click **"Add New Project"**
3. Find and select your **portfolio** repository
4. Click **"Deploy"** — no settings to change, Vercel auto-detects everything

✅ Your site will be live at: `https://portfolio-YOUR_USERNAME.vercel.app`

---

### STEP 4 — Custom Domain (Optional but Recommended)

1. Buy a domain (e.g., `muhammadshahbaz.com`) from:
   - [Namecheap](https://namecheap.com) (~$10/year)
   - [GoDaddy](https://godaddy.com)
2. In Vercel dashboard → Your project → **Settings → Domains**
3. Click **"Add Domain"** → enter your domain
4. Follow the DNS instructions Vercel shows you (takes 5–30 minutes)

---

## ✏️ CUSTOMIZATION CHECKLIST

Open `index.html` and update these things:

- [ ] **Your email** — Search for `shahbaz@yourdesigns.com` and replace
- [ ] **Web3Forms key** — Replace `YOUR_WEB3FORMS_ACCESS_KEY`
- [ ] **Social links** — Find the 4 `<a href="#">` links in the footer and update:
  - Behance: `https://behance.net/YOUR_USERNAME`
  - LinkedIn: `https://linkedin.com/in/YOUR_USERNAME`
  - Dribbble: `https://dribbble.com/YOUR_USERNAME`
  - Instagram: `https://instagram.com/YOUR_USERNAME`
- [ ] **Your photo** — Replace the `MS` placeholder in the About section with a real `<img>` tag
- [ ] **Portfolio projects** — Replace the placeholder cards with your real work screenshots
- [ ] **Stats** — Update the numbers (years, projects, clients) to match your real experience

---

## 📂 File Structure

```
portfolio/
├── index.html       ← Your entire website (single file)
├── vercel.json      ← Vercel deployment config
└── README.md        ← This guide
```

---

## 🔄 Making Updates After Launch

Any time you change `index.html`:

```bash
git add .
git commit -m "Update portfolio content"
git push
```

Vercel automatically redeploys in ~30 seconds. Your site updates live instantly.

---

## 📬 Contact Form — How It Works

- Built with **[Web3Forms](https://web3forms.com)** — completely free (up to 250 submissions/month)
- No backend server required — works on any static hosting
- You receive a formatted email with: Name, Email, Service needed, Budget, and Message
- You can also see all submissions in your Web3Forms dashboard

---

## 🛠️ Tech Stack

- Pure HTML, CSS, JavaScript — no frameworks, no build tools
- Google Fonts (Syne + DM Sans + Bebas Neue)
- Web3Forms for contact form
- Hosted on Vercel (free tier)

---

Built with ❤️ | Muhammad Shahbaz Portfolio 2025
