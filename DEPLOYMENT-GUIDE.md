# 🚀 How to Deploy Zara Nails Website to zara-nails.com

## Quick Start with Netlify (Recommended - 5 minutes)

### Step 1: Deploy to Netlify
1. Go to [https://www.netlify.com](https://www.netlify.com)
2. Click "Sign Up" (use GitHub, GitLab, or email)
3. Once logged in, click "Add new site" → "Deploy manually"
4. **Drag and drop** the entire `Zara Nails Web` folder into the deployment zone
5. Wait 30 seconds - Your site will be live at a random URL like `random-name-12345.netlify.app`

### Step 2: Connect Your Custom Domain (zara-nails.com)
1. In Netlify dashboard, go to your site settings
2. Click on "Domain management" → "Add custom domain"
3. Enter: `zara-nails.com`
4. Netlify will provide DNS instructions

### Step 3: Update DNS Settings
Go to where you bought your domain (GoDaddy, Namecheap, etc.) and update DNS:

**Option A - Using Netlify DNS (Easiest):**
- Point your domain's nameservers to Netlify's nameservers (they'll give you the exact values)

**Option B - Using Your Current DNS:**
Add these records:
- **A Record**: `@` → `75.2.60.5`
- **CNAME**: `www` → `your-site-name.netlify.app`

### Step 4: Enable HTTPS
- Netlify automatically provides free SSL certificate
- Your site will be secure (https://) within a few minutes

---

## Alternative Option: GitHub Pages

### If you prefer GitHub Pages:
1. Create a GitHub account at [https://github.com](https://github.com)
2. Create a new repository named `zara-nails-website`
3. Upload `index.html`, `styles.css`, and `script.js`
4. Go to repository Settings → Pages
5. Select main branch and save
6. Your site will be at `yourusername.github.io/zara-nails-website`
7. Add custom domain in settings

---

## Files Ready for Deployment
✅ index.html  
✅ styles.css  
✅ script.js  

All files are in: `C:\Andrej\Zara Nails Web\`

---

## Need Help?
- **Netlify Support**: [https://docs.netlify.com](https://docs.netlify.com)
- **Domain Help**: Contact your domain registrar (where you bought zara-nails.com)

## Quick Tips:
- Deployment is FREE
- Updates: Just drag and drop the folder again to update your site
- HTTPS/SSL is automatic and free
- No coding knowledge needed after setup
