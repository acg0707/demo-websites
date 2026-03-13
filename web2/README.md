# Cedar Grove Veterinary

A static demo website for a fictional veterinary clinic. Used as a fake client site for the managed website change-request tool.

## Structure

- **index.html** – Home page (hero, value props, hours, contact, featured image)
- **team.html** – 4 staff cards with headshot placeholders (veterinarians, vet tech)
- **services.html** – 6 services with titles and descriptions (wellness, vaccinations, surgery, etc.)
- **contact.html** – Clinic info, Get in Touch, contact form, map placeholder

## Preview Locally

```bash
cd demo-websites/web2
npx serve .
```

Then open [http://localhost:3000](http://localhost:3000) (or the port shown).

Or use Python:

```bash
cd demo-websites/web2
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Deploy to Netlify

1. Drag the `web2` folder into [Netlify Drop](https://app.netlify.com/drop), or
2. Connect your repo and set the publish directory to `web2`

No build step required—static HTML/CSS only.

## iframe Usage

The site is iframe-friendly by default. Use paths like:

- `/index.html`
- `/team.html`
- `/services.html`
- `/contact.html`
