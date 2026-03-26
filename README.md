# Travel Expenses+ Website

Static site rebuilt for GitHub Pages hosting — free replacement for Hostinger hosting plan.

## Files

| File | Page |
|------|------|
| `index.html` | Features / homepage |
| `instructions.html` | How to use the add-on |
| `faq.html` | Frequently asked questions |
| `contact.html` | Contact form |
| `terms.html` | Terms of service |
| `privacy.html` | Privacy policy |
| `style.css` | All styles |
| `nav.js` | Navigation + FAQ accordion |

## Deploying to GitHub Pages

1. Create a new GitHub repository (e.g. `travel-expenses-site`)
2. Upload all files in this folder to the repository root
3. Go to **Settings → Pages**
4. Under "Source", select **Deploy from a branch**
5. Choose **main** branch, **/ (root)** folder
6. Click **Save**
7. Your site will be live at: `https://yourusername.github.io/travel-expenses-site/`

## Pointing your custom domain (travelexpenses.geekinacape.com)

1. In GitHub Pages settings, add your custom domain: `travelexpenses.geekinacape.com`
2. GitHub will create a `CNAME` file automatically
3. In Hostinger DNS for `geekinacape.com`, update the `travelexpenses` record:
   - **Type:** CNAME
   - **Name:** travelexpenses
   - **Value:** `yourusername.github.io`
4. GitHub will automatically provision a free SSL certificate (allow up to 24 hours)

## Contact Form

The contact form on `contact.html` currently shows a confirmation message only.
To make it actually send emails, sign up at [Formspree.io](https://formspree.io) (free tier available) and update the form:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

Replace `YOUR_FORM_ID` with the ID from your Formspree dashboard, and remove the JavaScript `submit` handler at the bottom of `contact.html`.

## Notes

- All images are loaded from the original Hostinger CDN and YouTube. These will continue to work indefinitely.
- The site is fully responsive on mobile.
- No build tools or dependencies required — pure HTML/CSS/JS.
