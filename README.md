# SAJID ALBAB — Personal Portfolio Website

Personal branding and portfolio website for **Md Sajid Albab**, Keyword Researcher & Facebook/Google Ads Specialist based in Dhaka, Bangladesh.

## Tech Stack

- React 19 + TypeScript
- Vite + Tailwind CSS v4
- Framer Motion (`motion/react`) with `prefers-reduced-motion` support
- Lucide Icons

## Local Development

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run lint
```

## Personal Brand Asset & Content Management

All editable content, social links, CV download path, and asset placeholders are centralized in `src/data/portfolioContent.ts`:

1. **Profile Photo (`BRAND_ASSETS.profilePhotoUrl`)**:
   - Currently configured to use your uploaded photograph at `/assets/aistudio/Gemini_Generated_Image_fe98nrfe98nrfe98_3_b16199f4.jpg`.
   - You can update `profilePhotoUrl` in `src/data/portfolioContent.ts` or preview an alternate image directly in the browser using the **Change** button inside the Hero portrait frame.
2. **CV Download (`BRAND_ASSETS.cvDownloadUrl`)**:
   - Currently configured to serve the attached CV PDF at `/assets/aistudio/Profile__1__d56cb365.pdf`.
   - Replace that file or update `cvDownloadUrl` / `cvFileName` if you export a newer CV.
3. **Portfolio Case Studies (`INITIAL_CASE_STUDIES`)**:
   - The three initial entries are clearly marked as **Sample Templates**.
   - Use the **Edit** or **Add Case Study** buttons in the Portfolio section to replace them with verified client projects, then click **Export JSON** to copy the updated data back into `src/data/portfolioContent.ts`.
4. **Certifications & Education**:
   - Certificates support direct image uploads and credential URLs in the UI.
   - Education entries can be edited inline via **Edit Education** or updated directly in `INITIAL_EDUCATION`.
5. **Contact Form Direct Submissions (`BRAND_ASSETS.contactFormEndpoint`)**:
   - By default (`null`), the contact form validates every field and opens a pre-filled `mailto:sajidpramanik14@gmail.com` draft so no false submission success is ever shown.
   - To enable direct HTTPS submissions without a backend server, create a free endpoint on [Formspree](https://formspree.io) or [Web3Forms](https://web3forms.com) and paste the URL into `BRAND_ASSETS.contactFormEndpoint`.

## SEO & Indexing Files

- `index.html`: Title, meta description, Open Graph, Twitter card, canonical link placeholder, and Schema.org `Person` JSON-LD.
- `public/robots.txt`: Search crawler rules and sitemap location.
- `public/sitemap.xml`: XML sitemap.
- Update `https://sajidalbab.com/` in `index.html`, `public/robots.txt`, and `public/sitemap.xml` once your custom domain is active.

## Free Deployment Guide (GitHub + Vercel or Netlify)

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "Initial portfolio release"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### 2. Deploy on Vercel (Free Hobby Tier)

1. Sign in at [vercel.com](https://vercel.com) with GitHub.
2. Click **Add New Project** and import your repository.
3. Vercel automatically detects Vite (`Build Command: npm run build`, `Output Directory: dist`) and uses `vercel.json`.
4. Click **Deploy**. Automatic HTTPS is enabled on `*.vercel.app`.

### 3. Deploy on Netlify (Free Starter Tier)

1. Sign in at [app.netlify.com](https://app.netlify.com) with GitHub.
2. Click **Add new site -> Import an existing project**.
3. Netlify reads `netlify.toml` (`command = "npm run build"`, `publish = "dist"`).
4. Click **Deploy site**. Automatic HTTPS is enabled on `*.netlify.app`.

## Future Custom Domain & DNS Configuration

Once you purchase your custom domain (e.g. `sajidalbab.com`):

1. Add the domain in **Vercel -> Project Settings -> Domains** (or **Netlify -> Domain Management**).
2. In your domain registrar's DNS dashboard, add the exact records shown by your host:
   - **Apex domain (`@`)**: `A` record pointing to the host's IP (e.g. `76.76.21.21` for Vercel, or `75.2.60.5` for Netlify).
   - **`www` subdomain**: `CNAME` record pointing to the host target (e.g. `cname.vercel-dns.com` or `<your-site>.netlify.app`).
3. Wait for DNS propagation (usually 5–30 minutes).
4. Both Vercel and Netlify automatically provision a free **Let's Encrypt SSL/TLS certificate** and enforce HTTPS redirects.
5. Replace `https://sajidalbab.com/` in `index.html`, `public/robots.txt`, `public/sitemap.xml`, and `src/data/portfolioContent.ts` with your final domain.
