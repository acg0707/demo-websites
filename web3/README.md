# Northfield Wellness — Demo Website

A static demo site for a fictional veterinary clinic. Used for the managed website change-request tool demo.

## Structure

- `index.html` — Home
- `team.html` — Team
- `services.html` — Services
- `contact.html` — Contact
- `css/styles.css` — Shared styles

## Preview Locally

Open any page in a browser:

```bash
# From the web3 directory
cd web3
open index.html
```

Or use a simple local server (recommended for testing links):

```bash
cd web3
python3 -m http.server 8080
```

Then visit [http://localhost:8080](http://localhost:8080).

Or with Node.js:

```bash
npx serve .
```

## Deploy to Netlify

1. Connect your repo or drag the `web3` folder to [Netlify Drop](https://app.netlify.com/drop)
2. No build step required
3. Stable paths: `/index.html`, `/team.html`, `/services.html`, `/contact.html`
