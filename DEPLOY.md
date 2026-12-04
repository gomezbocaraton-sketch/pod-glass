# Deploying pod.glass — GitHub Pages + Cloudflare

Everything in this folder is ready to upload. Roughly twenty minutes end to end, most of
it waiting for DNS.

---

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The whole site. One file, no build step, no dependencies except Google Fonts. |
| `CNAME` | Tells GitHub Pages the custom domain is pod.glass. Do not rename or delete it. |
| `og-image.png` | The preview card shown when the link is shared in Messenger, WhatsApp, iMessage or Slack. |
| `favicon-32.png`, `icon-512.png`, `apple-touch-icon.png` | Browser tab and phone home-screen icons. |

---

## Part 1 — GitHub (about 5 minutes)

1. Sign in at **github.com**. Create an account if you do not have one.

2. Click **New repository**.
   - Name it `pod-glass` (the name is not public-facing, the domain is)
   - Set it **Public**. GitHub Pages requires public on free accounts.
   - Do not add a README, .gitignore or licence
   - Click **Create repository**

3. On the empty repo page, click **uploading an existing file**.

4. Drag in **all six files** from this folder at once. Commit.

5. Go to **Settings → Pages** (left sidebar).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save

6. Still on that page, **Custom domain** should already read `pod.glass` because of the
   CNAME file. If it does not, type it and save.

7. Leave **Enforce HTTPS** unchecked for now. It stays greyed out until the certificate
   issues, which cannot happen until DNS is pointed. Come back for it in Part 3.

---

## Part 2 — Cloudflare DNS (about 5 minutes)

In the Cloudflare dashboard, open **pod.glass → DNS → Records**.

### Add four A records

All four. GitHub serves Pages from all of them.

| Type | Name | IPv4 address | Proxy status |
|---|---|---|---|
| A | `@` | `185.199.108.153` | **DNS only** |
| A | `@` | `185.199.109.153` | **DNS only** |
| A | `@` | `185.199.110.153` | **DNS only** |
| A | `@` | `185.199.111.153` | **DNS only** |

### Add the www record

| Type | Name | Target | Proxy status |
|---|---|---|---|
| CNAME | `www` | `YOUR-USERNAME.github.io` | **DNS only** |

Replace `YOUR-USERNAME` with your actual GitHub username.

### Two settings that will break the site if you get them wrong

**Proxy status must be DNS only (grey cloud), not Proxied (orange cloud).** GitHub has to
reach your domain directly to issue its TLS certificate. With the orange cloud on, that
fails silently and you get a certificate error for days while you wonder why.

**SSL/TLS → Overview → encryption mode must be set to `Full`.** Not Flexible. Flexible
causes an infinite redirect loop with GitHub Pages, and it is the single most common way
this setup goes wrong.

---

## Part 3 — Finish (about 10 minutes of waiting)

1. Wait 10 to 20 minutes. DNS propagation is usually faster on Cloudflare but give it time.

2. Visit **https://pod.glass**. If you see a certificate warning, wait longer — GitHub is
   still issuing it.

3. Go back to **GitHub → Settings → Pages**. Once the certificate has issued, **Enforce
   HTTPS** becomes checkable. Check it.

4. Test on your phone, not just your laptop. Tap the pane and confirm it frosts.

5. Paste the link into a text message to yourself and confirm the preview card shows the
   navy image with the logo. That card is what designers and property managers see before
   they decide whether to tap.

**Optional, after it works:** you can switch the records to Proxied (orange cloud) for
Cloudflare's CDN and analytics. Only do this once HTTPS is enforced and working, and leave
SSL mode on Full.

---

## Part 4 — Email on the domain

The website and email are separate. The A records above handle the site; email needs **MX
records**, which do not conflict with them.

If you set up Google Workspace for `hello@pod.glass`, Google gives you the MX records to
paste into the same Cloudflare DNS page. During that setup, also add the three
authentication records Google provides:

- **SPF** — says which servers may send as you
- **DKIM** — signs your mail so it cannot be forged
- **DMARC** — tells receiving servers what to do with mail that fails the other two

Do all three the same day you set up the mailbox. A brand-new domain with no
authentication records lands in spam no matter how well the email is written, and you are
about to cold-email medical offices whose filters are unforgiving.

Then start slow: ten to fifteen emails a day for the first fortnight. New domains that
suddenly send volume get flagged.

---

## Making changes later

Edit `index.html` directly on GitHub — open the file, click the pencil icon, change the
text, commit. The live site updates in about a minute. No build step and nothing to
install.

Things you will want to change first:
- Swap the manufacturer photography in once your rep confirms what you may use
- Replace it with photographs of your own first installs as soon as you have them
- Add a Google review count and testimonials once you have them

---

## If something does not work

**Certificate error that will not clear** — the proxy is almost certainly on. Set all
records to DNS only and wait.

**Infinite redirect loop** — SSL/TLS mode is on Flexible. Change it to Full.

**404 from GitHub** — the CNAME file is missing or the Pages source branch is wrong.

**Site loads but fonts look wrong** — the Google Fonts stylesheet is blocked or still
loading. It will resolve itself; the page is designed to stay readable in the fallback.
