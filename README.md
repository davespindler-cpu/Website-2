# Fantasy Radio — Homepage v2

Editorial-style landing page with "Be the First to Know" waitlist form. Built with Next.js, ready for Vercel.

---

## How to Add to GitHub

### Step 1 — Create a new GitHub repo
1. Go to **github.com** → click **+** → **New repository**
2. Name it `fantasy-radio` (or anything you like)
3. Leave it **Public** or **Private** — both work with Vercel
4. Click **Create repository**

### Step 2 — Upload the files
1. On the repo page, click **"uploading an existing file"**
2. Unzip this folder on your computer
3. Open the unzipped folder so you can see `package.json`, `pages/`, `styles/`, etc.
4. Select **all files and folders inside** (not the folder itself) and drag them into GitHub
5. Click **Commit changes**

### Step 3 — Deploy to Vercel
1. Go to **vercel.com** → sign in with GitHub
2. Click **Add New Project**
3. Select your `fantasy-radio` repo → click **Import**
4. Vercel auto-detects Next.js — click **Deploy**
5. Done. You get a live URL immediately.

---

## Connect Email Collection

Edit `pages/api/waitlist.js` and uncomment one integration:

### Formspree (easiest — free)
1. Sign up at **formspree.io** → create a form → copy the form ID
2. In Vercel: **Project Settings → Environment Variables** → add:
   ```
   FORMSPREE_ID = your_form_id
   ```
3. Uncomment the Formspree block in `pages/api/waitlist.js`
4. Redeploy

### Mailchimp
Add to Vercel environment variables:
```
MAILCHIMP_API_KEY = your-api-key
MAILCHIMP_LIST_ID = your-audience-id
MAILCHIMP_SERVER  = us1
```

### Resend (emails yourself on each signup)
```
RESEND_API_KEY = re_xxxxxxxxxxxxx
```
Update the `to:` field in the API route to your email address.

---

## Local Development
```bash
npm install
npm run dev
# → http://localhost:3000
```

---

## File Structure
```
fantasy-radio/
├── pages/
│   ├── index.js          ← Main homepage
│   ├── _app.js
│   ├── _document.js
│   └── api/
│       └── waitlist.js   ← Email collection API
├── components/
│   ├── WaitlistForm.js
│   └── WaitlistForm.module.css
├── styles/
│   ├── globals.css
│   └── Home.module.css
├── public/               ← Add favicon.ico here
├── package.json
├── next.config.js
└── .gitignore
```

---

## Customization

**Colors** — edit CSS variables in `styles/globals.css`:
```css
--red:   #C8102E;   /* accent red */
--cream: #F7F4EF;   /* background */
--ink:   #111111;   /* text */
```

**Brand name** — search and replace "Fantasy Radio" across all files

**Waitlist perks** — edit the `.perks` section in `pages/index.js`

**Features** — edit the `FEATURES` array in `pages/index.js`
