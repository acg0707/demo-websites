# Riverbend Animal Care

A simple static demo website for a fictional veterinary clinic. Built for use as a fake client site in managed website change-request tools.

## File Structure

```
web1/
├── index.html      # Home page
├── team.html       # Team page (4 staff members)
├── services.html   # Services page (6 services)
├── contact.html    # Contact page
├── css/
│   └── styles.css  # Shared styles
└── README.md
```

## How to Preview Locally

**Option 1: Open directly in browser**
- Double-click `index.html`, or
- Right-click → Open with → your browser

**Option 2: Use a simple local server (recommended for proper paths)**

With Python installed:
```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open http://localhost:8000 in your browser.

With Node.js (npx):
```bash
npx serve
```

## Deploying to Netlify

1. Drag and drop the entire `web1` folder into [Netlify Drop](https://app.netlify.com/drop), or
2. Connect your git repository and set the publish directory to the folder containing these files

No build step required—it's plain HTML/CSS.

## Pages & URLs

| Page   | URL           |
|--------|----------------|
| Home   | /index.html    |
| Team   | /team.html     |
| Services | /services.html |
| Contact | /contact.html  |

## Iframe-Friendly

The site works well in iframes. No `X-Frame-Options` or restrictive headers are set (handled by your host). The layout is responsive and adapts to constrained widths.
