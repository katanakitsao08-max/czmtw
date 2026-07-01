# WelfareMS — Deployment Checklist

Follow these steps in order. Don't skip ahead — each step depends on the previous one.

---

## Step 1 — Apply the Database Schema

1. Go to [supabase.com](https://supabase.com) and open your project
2. Click **SQL Editor** in the left sidebar
3. Click **New query**
4. Open the file `supabase/schema.sql` from this project
5. Copy the entire contents and paste into the SQL editor
6. Click **Run**
7. Confirm you see a success message (no red errors)

> This creates all tables, views, RLS policies, and seeds the default contribution types.

---

## Step 2 — Push to GitHub

```bash
# Inside the welfare-app folder:

git init
git add .
git commit -m "Initial commit — WelfareMS"

# Create a new repo on github.com first, then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

> The `.env` file is gitignored and will NOT be pushed — that's correct and safe.

---

## Step 3 — Import into Vercel

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **Add New → Project**
3. Click **Import** next to your GitHub repository
4. On the configuration screen:
   - **Framework Preset:** Vite *(Vercel usually auto-detects this)*
   - **Root Directory:** leave as `/` (default)
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
5. **Do not deploy yet** — go to Step 4 first

---

## Step 4 — Add Environment Variables in Vercel

Still on the Vercel import screen, scroll down to **Environment Variables** and add:

| Name | Value |
|------|-------|
| `VITE_SUPABASE_URL` | `https://icqnymcdsrjftkzndavw.supabase.co` |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | *(your Supabase anon key from `.env.example`)* |

Make sure both are set for **Production**, **Preview**, and **Development** environments.

Now click **Deploy**.

---

## Step 5 — Note your Vercel URL

Once the deploy finishes, Vercel gives you a URL like:

```
https://welfare-ms.vercel.app
```

Copy it — you need it for the next step.

---

## Step 6 — Whitelist your URL in Supabase Auth

1. Go to your Supabase project
2. Click **Authentication** in the left sidebar
3. Click **URL Configuration**
4. Set **Site URL** to your Vercel URL:
   ```
   https://welfare-ms.vercel.app
   ```
5. Under **Redirect URLs**, click **Add URL** and add:
   ```
   https://welfare-ms.vercel.app/**
   ```
6. Click **Save**

> Without this, login will fail with a redirect error.

---

## Step 7 — Create your first admin account

1. Visit your live Vercel URL
2. Click **Sign up** on the login screen
3. Enter your email and a strong password
4. Check your email for a confirmation link from Supabase
5. Click the confirmation link
6. Return to the app and sign in

> Supabase sends a confirmation email by default. If you don't receive it, check your spam folder or disable email confirmation in Supabase: **Authentication → Providers → Email → disable "Confirm email"** (fine for internal tools).

---

## Step 8 — Verify everything works

Go through each section and confirm:

- [ ] **Dashboard** loads with zero stats (expected on first run)
- [ ] **Members → Add Member** — register a test member
- [ ] **Contributions → Record Payment** — record a payment for that member
- [ ] **Payouts → New Request** — submit a test welfare request
- [ ] **Reports** — check member summary shows the test member

---

## Ongoing Deployments

After the first deploy, every `git push` to `main` will automatically trigger a new Vercel deployment. No manual steps needed.

```bash
# Make a change, then:
git add .
git commit -m "your change description"
git push
# Vercel redeploys automatically
```

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| White screen / console errors on load | Env vars missing in Vercel | Check Step 4, redeploy |
| "Failed to fetch" on every page | Schema not applied | Run Step 1 again |
| Login redirects to wrong URL | Supabase URL not whitelisted | Repeat Step 6 |
| No confirmation email | Supabase email not configured | Disable email confirmation in Supabase Auth settings |
| Build fails on Vercel | Node/Vite version mismatch | Add `"engines": {"node": ">=18"}` to package.json |

---

## Support Contacts (update before handover)

- **Technical issues:** _________________
- **Supabase project:** `icqnymcdsrjftkzndavw`
- **Vercel project URL:** _________________
- **GitHub repo:** _________________

