# Vercel Deployment Guide

Deploying entirely static sites (HTML/CSS/JS) like Prime Systems on Vercel is incredibly fast and free. 
Since you don't have a complicated build process, Vercel will simply copy your files and host them on their global CDN.

Here is the step-by-step guide to get your site live in 5 minutes:

### Prerequisites
1. You need a free [GitHub](https://github.com/) account.
2. You need a free [Vercel](https://vercel.com/) account (you can sign up using your GitHub account).

---

### Step 1: Upload your code to GitHub
Vercel works best when it builds directly from a GitHub repository.

1. Go to your GitHub account and click **New Repository**.
2. Name it something like `primesystems-website` and make it Private or Public (doesn't matter).
3. Do not add a README or .gitignore yet, just click **Create repository**.
4. Since you have the code locally on your Windows machine, open your terminal (PowerShell or Command Prompt) in your `c:\Users\bogda\Desktop\Primesys` folder.
5. Run the following git commands sequentially to push your code:
   ```bash
   git init
   git add .
   git commit -m "Initial commit of Prime Systems website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/primesystems-website.git
   git push -u origin main
   ```
   *(Make sure to replace `YOUR_USERNAME` with your actual GitHub username).*

---

### Step 2: Deploy to Vercel
Now that your code is on GitHub, Vercel can pull it.

1. Log into your [Vercel Dashboard](https://vercel.com/dashboard).
2. Click the **"Add New..."** button and select **Project**.
3. Under "Import Git Repository", find the `primesystems-website` repository you just created and click **Import**.
4. You will be taken to the "Configure Project" screen:
   - **Project Name:** `primesystems` (or whatever you prefer)
   - **Framework Preset:** Vercel automatically detects HTML/CSS. Leave it as **Other**.
   - **Build Command:** Leave empty (none required).
   - **Output Directory:** Leave empty (none required).
5. Click the bright blue **Deploy** button.

### Step 3: Wait 30 seconds
Vercel will quickly upload your assets and generate a live URL for you (something like `primesystems.vercel.app`).

---

### Step 4: Add your custom domain (primesystems.ro)
Once the deployment finishes, you'll want to point your real domain to Vercel instead of the generated `.vercel.app` one.

1. Go to your project dashboard on Vercel, click the **Settings** tab.
2. Click on **Domains** in the sidebar.
3. Enter `primesystems.ro` and click **Add**.
4. Vercel will ask if you want to add `www.primesystems.ro` as well. Say yes (usually recommended to redirect the bare domain to `www` or vice versa).
5. Vercel will give you **DNS Records** (usually an A Record and/or a CNAME record) to copy.
6. **Go to your domain registrar** (where you bought primesystems.ro, e.g., RoTLD or your cPanel host if they manage your DNS).
7. Go to the DNS Management / Zone Editor.
8. Delete the old A/CNAME records pointing to your old host.
9. Add the new A/CNAME records precisely as Vercel instructed.
10. Go back to Vercel; the Domains page will show "Valid Configuration" once the DNS propagates (can take minutes to a few hours).

### Future Updates
Because your project is now linked to GitHub, anytime you modify a file on your computer and push it to GitHub (using `git commit` and `git push`), Vercel will **automatically** deploy the new version of your site within seconds!
