# NOKORI Landing Page

This directory is a static landing page bundle. It can be hosted as-is on
GitHub Pages, Netlify, Vercel, Cloudflare Pages, or any static web server.

## Files

- `index.html`: landing page
- `privacy.html`: public privacy policy page
- `support.html`: public support page
- `styles.css`: shared styles
- `assets/icon.png`: local copy of the NOKORI app icon

## Local Preview

From the project root:

```bash
python3 -m http.server 8080 -d landing
```

Then open:

```text
http://localhost:8080
```

To preview from another phone on the same Wi-Fi, replace `localhost` with the
Mac's local IP address:

```text
http://<mac-local-ip>:8080
```

## Public Hosting Options

Choose one public hosting path before sharing with testers:

- GitHub Pages: convenient if the repository or Pages setting can publish this
  directory.
- Netlify / Vercel / Cloudflare Pages: upload or connect the repository and set
  the publish directory to `landing`.
- Static server: upload the contents of `landing/` to the public web root.

No `.env`, Supabase keys, DB passwords, or service-role secrets are needed for
this page.

