# Arisuu — Bloxburg Build Portfolio

A cozy, earthy-toned Bloxburg portfolio with your uploaded build screenshots, interactive gallery, bubble-pop sounds, custom crosshair, Google Forms commission request form, and an owner-only route to manage submissions in Google Forms.

## Files

- `index.html` — the complete website.
- `assets/` — the 12 Bloxburg portfolio images plus a contact sheet.
- `google-form-config.js` — paste your Google Form responder URL here.
- `Create-Arisuu-Google-Form.gs` — optional Google Apps Script that creates the form, a response spreadsheet, and Gmail notifications.

## 1. Create the Google Form automatically

1. Sign in to the Google account where you want the commissions and notifications to go.
2. Open [https://script.google.com/](https://script.google.com/) and choose **New project**.
3. Open the included `Create-Arisuu-Google-Form.gs` file, copy all its code, and paste it into the Apps Script editor, replacing the starter code.
4. Save the project. Select the function `createArisuuRequestForm` at the top, then click **Run**.
5. Google will ask you to authorise the script. Review the permissions and continue using your own Google account.
6. After it finishes, open the **Execution log**. Copy the value after `FORM_RESPONDER_URL=`. This is the public responder link for the website. Do not use the editor link.

The script creates:
- A form with Roblox username, contact email, build type, preferred style, budget, payment method, and optional notes.
- The only payment options: **Bloxburg Cash**, **Robux**, and **Real-life money**.
- A Google Sheets response spreadsheet in your Drive.
- An email notification trigger that emails each new request to `namisasitoula@gmail.com`.

Run the setup function once only. The script saves the form and spreadsheet IDs and prevents accidental duplicate creation.

## 2. Connect the form to your website

1. Open `google-form-config.js` in VS Code.
2. Replace `PASTE_YOUR_GOOGLE_FORM_RESPONDER_URL_HERE` with the `FORM_RESPONDER_URL` you copied from the Apps Script execution log. Keep the quotation marks.
3. Save the file.

The Google Form will then appear inside the commission section of the website. The form itself handles validation and saving responses.

## 3. View your requests privately

- Visit [https://forms.google.com/](https://forms.google.com/) and sign in with the same Google account that created the form.
- Open **Arisuu | Bloxburg Build Request** and select its **Responses** tab.
- You can also open the automatically created **Arisuu | Bloxburg Build Requests** spreadsheet in Google Drive.
- New submissions trigger a notification email to `namisasitoula@gmail.com`.

The owner-access link on the public website only opens Google's Forms page. Google sign-in controls who can view the form and its responses; the website does not expose the response list to visitors.

## 4. Upload to GitHub Pages

Upload the *contents* of this folder to the root of your GitHub repository, keeping the structure:

```text
your-repository/
├── index.html
├── google-form-config.js
├── README.md
├── Create-Arisuu-Google-Form.gs
└── assets/
    ├── warm-cottage-garden.jpg
    ├── modern-evening-exterior.jpg
    ├── ...other Bloxburg photos...
    └── contact_sheet.jpg
```

The `assets` folder must sit beside `index.html`, not inside another folder. Then enable **Settings → Pages → Deploy from a branch → main → /(root)**.

## Notes

- Do not paste the Google Form editor URL into the public website. Use only the responder URL (`FORM_RESPONDER_URL`).
- The form and spreadsheet are private to the Google account that owns them unless you deliberately share them.
- The website is not a private database dashboard. Requests are managed in Google Forms and its response spreadsheet, where Google account sign-in protects the data.
- For real-life payment arrangements, involve a parent or guardian and agree on terms safely before any work starts. Never request passwords, payment card details, or private account information.
- Bubble sounds start after visitor interaction and can be turned off with the sound toggle. The custom cursor is shown on desktop pointer devices; mobile uses the normal touch cursor.
