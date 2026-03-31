# Done4U — Website Customization & Hosting Guide

---

## 📝 PART 1: EDITABLE TEXT (Copy Guide)

Open `index.html` in any text editor (Notepad, VS Code, etc.) and find these sections to update.

---

### 🔷 NAV BAR
```
"Done4U" — your business name (appears top left and footer)
"Book a Task →" — your call-to-action button text
```

---

### 🔷 HERO SECTION (the big top section)

| Placeholder | What to change it to |
|---|---|
| `Now serving London, Ontario` | Your city / service area |
| `Chores? Consider it done.` | Your main headline |
| `Done4U connects you with trusted locals...` | Your 1–2 sentence pitch |
| `200+ Londoners already use Done4U` | Update as your numbers grow |
| `4.9 average rating` | Update with your real rating |

---

### 🔷 HOW IT WORKS
The 4 steps are generic and should work as-is. If your booking process is different (e.g. you use an app, a phone number, a specific platform), update each step description to match your real flow.

---

### 🔷 SERVICES SECTION

For each service card, update:
- The **emoji** (to match the service)
- The **service name**
- The **description**
- The **price** (e.g. `From $40/hr`) — or remove the price tag if you prefer to quote per job

To **add a service**: copy one `<div class="service-card">` block and paste it. The grid handles layout automatically.

To **remove a service**: delete the entire `<div class="service-card">...</div>` block.

---

### 🔷 STATS / SOCIAL PROOF

| Placeholder | Replace with |
|---|---|
| `200+` tasks completed | Your real number (update regularly!) |
| `4.9★` rating | Your real average |
| `2hr` avg booking time | Your real average |
| `100%` vetted helpers | Keep or adjust |

**Reviews** — Replace the 3 sample reviews with real ones from happy customers. Format:
```
"Quote from customer."
— First Name L., Neighbourhood
```

---

### 🔷 ABOUT SECTION

Update:
- The two paragraphs to describe your real story
- The 4 bullet point perks if anything doesn't apply to your business

---

### 🔷 CONTACT SECTION

| Placeholder | Replace with |
|---|---|
| `hello@done4u.ca` | Your real email address |
| `London, Ontario` | Your service area |
| The dropdown options | Your actual services |

> ⚠️ **Note:** The form button currently doesn't send emails automatically. See Part 3 (Hosting) for how to connect it to a real form service.

---

### 🔷 FOOTER

- Update the copyright year if needed
- Add links to a real Privacy Policy / Terms page when you have them

---

## 🎨 PART 2: COLOURS & FONTS

All colours are set at the top of the `<style>` block using CSS variables. Find this section:

```css
:root {
  --green: #1a3a2a;       /* Dark green — main brand colour */
  --green-mid: #2d5c42;   /* Medium green — accents */
  --lime: #b5e048;        /* Lime/yellow-green — highlight colour */
  --lime-dark: #93bc2e;   /* Darker lime — button hover */
  --cream: #f5f0e8;       /* Off-white background */
  --ink: #111810;         /* Near-black text */
  --muted: #5a6355;       /* Grey-green for body text */
}
```

To change the brand colour, update `--green` and `--green-mid`. To change the accent colour, update `--lime`.

**Fonts** are loaded from Google Fonts at the top of the file:
- **Bricolage Grotesque** — headlines and UI
- **Instrument Serif** — italic accent text

To change fonts, swap the Google Fonts URL and update `--sans` / `--serif` in `:root`.

---

## 🌐 PART 3: HOSTING (How to get it online)

### Option A — Netlify (Free, Easiest — Recommended)
1. Go to [netlify.com](https://netlify.com) and create a free account
2. Click **"Add new site" → "Deploy manually"**
3. Drag and drop your `index.html` file into the upload box
4. Netlify gives you a free URL like `done4u.netlify.app` instantly
5. To use your own domain (e.g. `done4u.ca`): go to **Domain Settings** in Netlify and follow the steps

**Cost:** Free for basic hosting. ~$15/yr for a `.ca` domain (buy from Namecheap or Google Domains).

---

### Option B — GitHub Pages (Free, Slightly Technical)
1. Create a free account at [github.com](https://github.com)
2. Create a new repository named `done4u` (or any name)
3. Upload your `index.html` file
4. Go to **Settings → Pages → Source → main branch**
5. Your site goes live at `yourusername.github.io/done4u`

---

### Option C — Squarespace / Wix (Paid, Easiest Long-Term)
If you want a drag-and-drop editor and don't want to touch code, consider:
- **Squarespace** (~$23/mo) — beautiful templates, built-in forms
- **Wix** (free tier available) — very beginner-friendly

You won't use this HTML file in that case — but the copy and structure from this file is a great reference.

---

## 📬 PART 4: MAKING THE CONTACT FORM WORK

The form on the website currently doesn't send emails. To fix this, use one of:

### Formspree (Free, Easiest)
1. Go to [formspree.io](https://formspree.io) and sign up free
2. Create a new form — you'll get a form endpoint URL like `https://formspree.io/f/abcxyz`
3. In `index.html`, find the `<div class="contact-form">` section
4. Wrap the form inputs in: `<form action="https://formspree.io/f/YOUR_ID" method="POST">`
5. Submissions will arrive in your email inbox automatically

---

## ✅ LAUNCH CHECKLIST

Before going live, make sure you've:

- [ ] Updated your real contact email
- [ ] Replaced placeholder reviews with real ones
- [ ] Updated your service prices (or removed them)
- [ ] Connected the contact form (Formspree or similar)
- [ ] Bought your domain name (e.g. done4u.ca)
- [ ] Tested on mobile (resize your browser or use a phone)
- [ ] Added yourself to Google Maps / Google Business Profile (free — huge for local SEO)
- [ ] Shared the link on your personal Facebook / Instagram / Nextdoor

---

*Built with ❤️ for Done4U, London Ontario.*
