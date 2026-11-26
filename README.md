# Eternal AI: deploy guide

## 1. Get an API key
Create an account at console.anthropic.com, add billing, and create an API key. Usage is billed to you.

## 2. Put the project online (Vercel, free plan works)
1. Create a free account at vercel.com and a free GitHub account.
2. Upload this folder to a new GitHub repository (GitHub > New repository > "uploading an existing file").
3. In Vercel: Add New > Project > import that repository > Deploy.
4. In Vercel: Project > Settings > Environment Variables. Add `ANTHROPIC_API_KEY` with your key. Then Deployments > Redeploy.
5. Open the .vercel.app address and test it.

## 3. Use your own domain
Buy a domain (for example eternalai.in), then Vercel > Project > Settings > Domains > Add and follow the DNS steps.

## 4. Replace YOURDOMAIN.com
Edit `index.html`, `robots.txt` and `sitemap.xml` and replace every `YOURDOMAIN.com` with your real domain. Commit the change.

## 5. Get it on Google
1. Go to search.google.com/search-console and add your site as a property (verify by DNS or HTML tag).
2. Open Sitemaps and submit `sitemap.xml`.
3. Use URL Inspection > Request indexing for your home page.
Google usually takes days to weeks to list a new site. Ranking depends on content and links over time.

## Cost and safety
- Each generation costs a small amount of API credit. Set a monthly spend limit in the Anthropic console.
- `api/generate.js` has a basic per-IP limit. For heavy traffic, add a stronger limiter (Upstash or Vercel KV).
- Never put your API key in index.html.

## Make it an app (included)
The site is now an installable app (PWA). After you deploy it on https (Vercel does this automatically):
- **Android (Chrome):** open the site > tap "Install app" on the page, or the browser menu > Install app / Add to Home screen.
- **iPhone (Safari):** Share > Add to Home Screen.
- **Desktop (Chrome/Edge):** click the install icon in the address bar.
It opens full screen with its own icon. The AI still needs internet to generate.

## Optional: Google Play Store
Free to build, but Google Play needs a one-time US$25 developer account. Use https://www.pwabuilder.com : enter your live site address, choose Android, download the package, and upload it to Play Console. Apple's App Store costs US$99 a year and needs a Mac.
