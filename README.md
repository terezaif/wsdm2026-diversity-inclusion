# wsdm2026-diversity-inclusion

# WSDM 2026 Workshop Series Website

Website for the **Ethics and Inclusive Collaboration** workshop series at WSDM 2026 conference in Boise, Idaho.

## About

This one-page website provides information about three workshops focused on:
1. Privilege and Ethics in Data
2. Non-violent Communication
3. Inclusive Meeting Culture

Target audience includes people from underrepresented groups in STEM and allies interested in promoting inclusivity in research environments.

## Technical Details

- **Stack:** Static HTML with Tailwind CSS (via CDN)
- **Fonts:** Poppins, Cormorant, Nova Square (Google Fonts)
- **Deployment:** Netlify
- **No build process required** - pure static site

## Running Locally

### Option 1: Python HTTP Server (Simplest)

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then visit: `http://localhost:8000`

### Option 2: Live Server with Auto-reload

```bash
npx live-server
```

### Option 3: VS Code Live Server Extension

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## Deployment

### Netlify (Current Setup)

This site auto-deploys from the `main` branch via Netlify.

**Manual Deploy:**
```bash
git add .
git commit -m "Update content"
git push origin main
```

Netlify will automatically rebuild and deploy.

### First-time Netlify Setup

1. Go to [netlify.com](https://netlify.com)
2. Connect your GitHub repository
3. Build settings:
   - Build command: (leave empty)
   - Publish directory: `/` or `.`
4. Deploy!

## Project Structure

```
.
├── index.html          # Main website file
├── README.md          # This file
└── .gitignore         # Git ignore rules
```

## Customization

- **Colors:** Custom Tailwind palette defined in the `<script>` section
- **Content:** All text is in `index.html` - no separate data files
- **Images:** Organizer photos use placeholder avatars (update as needed)

## Contact

For questions about the workshop, contact the organizing committee:
- M.Sc. Leonie Thieme (Hannover Medical School)
- M.Sc. Marcel Schack (Hannover Medical School)  
- Dr. Tereza Iofciu (Data Leadership)

## Registration

Registration form: https://forms.gle/fRAPb8AyLjj3cTMW6

---

**Event Date:** February 26th, 2026  
**Location:** WSDM 2026, Boise, Idaho, USA