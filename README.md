# SoilSense

SoilSense is a responsive Hindi-language landing page and interactive demo for an affordable soil-moisture sensor concept for small farmers. It explains the proposed product, shows a crop/soil moisture simulator, and lets visitors email feedback through EmailJS.

> **Project status:** This is a front-end demo. It does not read data from a physical sensor, send real SMS/WhatsApp alerts, or store feedback in a database.

## Features

- Responsive landing page with product overview, pricing concept, and project roadmap.
- Interactive demo with crop, soil type, and moisture controls.
- Simulated SMS/WhatsApp alert preview; the “send test” action is only a demo.
- Feedback form that sends submissions to the configured email through EmailJS.
- Failed submissions are preserved in browser local storage so they are not lost on refresh.
- Hindi content with responsive styling and icons.

## Project files

```text
.
├── index.html
└── images/
    ├── hero-farm.jpg
    └── prototype.jpg
```

The page loads Tailwind CSS, Lucide icons, Google Fonts, and the EmailJS browser SDK from CDNs.

## EmailJS setup

The feedback form uses EmailJS directly from the browser; this project does not need a backend or server-side API.

1. In EmailJS, add an **Email Service** and connect the mailbox that should send the email.
2. Create an **Email Template**. Set its recipient (`To Email`) to the address that should receive feedback.
3. Use these template variables in the subject/body:

   ```text
   {{name}}
   {{village}}
   {{suggestion}}
   ```

4. The current account's **Public Key**, **Service ID**, and **Template ID** are already set in `EMAILJS_CONFIG` near the top of the main page script in `index.html`. If you connect a different EmailJS account, replace the `publicKey`, `serviceId`, and `templateId` values there.

The Public Key is intended for browser use. **Never put an EmailJS Private Key or other secret in `index.html`.** Configure any available EmailJS domain restrictions and abuse protections for your account.

## Run locally

Open `index.html` directly for a quick visual preview. For a more realistic test, run a local static server from the project directory:

```powershell
py -m http.server 8000
```

Then open `http://localhost:8000`. The feedback form requires valid EmailJS IDs, a configured service/template, and an internet connection.

## Deploy to Vercel

1. Push this project to a Git repository and import it into Vercel.
2. Set **Framework Preset** to **Other**.
3. Leave **Build Command** empty.
4. Set **Output Directory** to `.` and make sure the selected project root contains `index.html`.
5. Deploy, submit a test feedback entry, and check the receiving inbox and spam folder.

No build step or Vercel environment variable is needed for this static setup. EmailJS IDs are configured in `index.html`.
