# pdfsforall.com

A static one-page site. It has no build step, no JavaScript, no external fonts and no trackers.

Files: `index.html`, `privacy.html`, `favicon.svg`, `robots.txt`.

## Before you deploy

1. No phone number is listed yet (removed Dec 9 until a phone line exists). To add one later, put a `<li><a href="tel:+1-XXX-XXX-XXXX">(XXX) XXX-XXXX</a></li>` line in the contact list in `index.html`.
2. Check that `casey@pdfsforall.com` receives mail (see DNS notes below).
3. Re-check the deadline dates in the "Why now" table against the DOJ and HHS rules before launch.

## Deploy on Cloudflare Pages

### Option A: drag-and-drop upload (fastest)
1. Cloudflare dashboard, then **Workers & Pages**, **Create**, **Pages**, **Upload assets**.
2. Name the project `pdfsforall` and drop in this folder. Leave out `README.md` if you like; it does no harm.
3. Deploy. The site goes live at `pdfsforall.pages.dev`.
4. To update, open the project, choose **Create new deployment** and upload the folder again.

### Option B: connect a Git repo (auto-deploys on push)
1. Push this folder to a GitHub or GitLab repo, as the repo root or a subfolder.
2. **Workers & Pages**, **Create**, **Pages**, **Connect to Git**, then pick the repo.
3. Build settings: Framework preset **None**, build command **empty**, build output directory `/`. If the site is in a subfolder, use that folder, for example `sites/pdfsforall`.
4. Save and deploy. Every push to the main branch then redeploys.

## Custom domain and DNS

1. Buy `pdfsforall.com`. Cloudflare Registrar is the simplest, because DNS is already on Cloudflare. If you buy it elsewhere, add the site to Cloudflare and change the nameservers at your registrar to the two Cloudflare gives you.
2. In the Pages project, go to **Custom domains**, **Set up a domain**, then add `pdfsforall.com` and `www.pdfsforall.com`. Cloudflare creates the CNAME records and the HTTPS certificate itself.
3. Redirect `www` to the bare domain with a Cloudflare **Redirect Rule** (or **Bulk Redirects**): `www.pdfsforall.com/*` to `https://pdfsforall.com/${1}`, status 301. The pages use `https://pdfsforall.com/` as their canonical URL.

### Email for casey@pdfsforall.com
- **Receiving only, free:** Cloudflare **Email Routing** forwards `casey@` to your personal inbox. It adds the MX and SPF records for you.
- **Sending as casey@:** use Google Workspace, Microsoft 365, Zoho Mail or Fastmail. Add their MX, SPF (TXT) and DKIM records, and remove the Email Routing MX records first, since you can't use both.
- Add a DMARC record either way, for example a TXT record at `_dmarc` with `v=DMARC1; p=none; rua=mailto:casey@pdfsforall.com`. Tighten it to `p=quarantine` once mail is flowing correctly.

## GitHub Pages (alternative)
Push to a repo, then go to **Settings**, **Pages**, **Deploy from branch** and pick the folder. Add a `CNAME` file containing `pdfsforall.com`. At your DNS host, point the apex to GitHub's A records (185.199.108.153 / .109 / .110 / .111) and `www` as a CNAME to `<user>.github.io`.

## Wording rules (keep these when editing)
- Never say "compliant", "guaranteed compliance" or anything that sounds like legal protection. Say "checked against WCAG 2.1 AA and PDF/UA".
- Keep "not legal advice" next to the deadline table.
- Don't add testimonials, client logos, "trusted by" lines or stats until they're real.
