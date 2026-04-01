# 🌐 GoDaddy DNS Setup for Netlify - Step by Step

## Prerequisites
- You've deployed your site to Netlify
- You own zara-nails.com through GoDaddy
- You have your GoDaddy login credentials

---

## Method 1: Using A Records (Recommended)

### Step 1: Log into GoDaddy
1. Go to [https://www.godaddy.com](https://www.godaddy.com)
2. Click "Sign In" (top right)
3. Enter your credentials

### Step 2: Access DNS Management
1. Click on your profile name → "My Products"
2. Find "zara-nails.com" in your domains list
3. Click the **three dots (⋯)** or "Manage" next to the domain
4. Click "DNS" or "Manage DNS"

### Step 3: Delete Existing A Records
1. Look for any existing **A** records with:
   - Type: `A`
   - Name: `@`
2. Click the **trash/delete icon** next to each one
3. Confirm deletion

### Step 4: Add Netlify A Record
Click "Add" or "Add New Record" button:

**Record 1:**
- **Type:** A
- **Name:** @ (or leave blank, this represents your root domain)
- **Value/Points to:** `75.2.60.5`
- **TTL:** 600 seconds (or 1 hour - default is fine)
- Click "Save"

### Step 5: Update or Add WWW CNAME
Look for CNAME record with name "www":

**If it exists:**
- Click edit/pencil icon
- Change **Value/Points to:** `[your-site-name].netlify.app`
- Click "Save"

**If it doesn't exist, add new:**
- **Type:** CNAME
- **Name:** www
- **Value/Points to:** `[your-site-name].netlify.app`
- **TTL:** 3600 seconds (1 hour)
- Click "Save"

### Step 6: Save Changes
- Click "Save" or "Save All" at the bottom
- GoDaddy will process your changes

---

## Method 2: Using Netlify DNS (Alternative - Easier Long Term)

### Step 1: In Netlify
1. Go to your site → "Domain settings"
2. Click "Add custom domain"
3. Enter "zara-nails.com"
4. Netlify will give you 4 nameservers like:
   - `dns1.p01.nsone.net`
   - `dns2.p01.nsone.net`
   - `dns3.p01.nsone.net`
   - `dns4.p01.nsone.net`
5. **Copy these nameservers**

### Step 2: In GoDaddy
1. Go to "My Products" → Find your domain
2. Click "Manage" → Go to "Nameservers" section
3. Click "Change" or "Manage"
4. Select "Enter my own nameservers (advanced)"
5. Replace ALL existing nameservers with the 4 Netlify nameservers
6. Click "Save"

### Wait Time
- DNS changes take 10 minutes to 48 hours (usually 1-2 hours)
- Netlify will automatically configure everything

---

## How to Check If It's Working

### Immediate Check:
1. Open Command Prompt or PowerShell
2. Type: `nslookup zara-nails.com`
3. You should see Netlify's IP address (75.2.60.5)

### Browser Check:
1. Wait 30-60 minutes after DNS changes
2. Go to `https://zara-nails.com` in your browser
3. Your Zara Nails website should appear!

---

## Important Notes:

✅ **SSL/HTTPS**: Netlify automatically provides free SSL certificate after domain is connected

✅ **Wait Time**: DNS propagation can take up to 48 hours, but usually works within 1-2 hours

✅ **Clear Cache**: If it doesn't work immediately, clear your browser cache or try incognito mode

⚠️ **Important**: After changing DNS, your old website (if any) will be replaced with the new one

---

## Troubleshooting

**Problem:** Site still shows old content
- Clear browser cache (Ctrl + Shift + Delete)
- Try incognito/private browsing mode
- Wait a bit longer (DNS can be slow)

**Problem:** "Site not secure" warning
- Wait 5-10 minutes after domain connects
- Netlify needs time to provision SSL certificate
- Check Netlify dashboard for SSL status

**Problem:** Page not found
- Verify DNS records in GoDaddy are correct
- Check in Netlify that domain shows as "Active"
- Run: `ping zara-nails.com` to verify it points to Netlify

---

## Need Your Netlify Site Name?
1. Log into Netlify
2. Go to your site dashboard
3. Look at the site name (e.g., "adorable-unicorn-12345")
4. Your full Netlify URL is: `adorable-unicorn-12345.netlify.app`

---

## Quick Visual Reference for GoDaddy DNS:

```
Type    Name    Value/Points To              TTL
----    ----    ---------------              ---
A       @       75.2.60.5                   600
CNAME   www     your-site-name.netlify.app  3600
```

---

Good luck! Your site should be live shortly! 🎉
