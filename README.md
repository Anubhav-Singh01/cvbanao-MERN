# CV Banao

An original resume-builder interface inspired by the *workflow* of modern CV builders: create an account, select a template, edit resume sections in a live builder, save drafts, and print/save a PDF.

## Run it

```powershell
cd C:\Users\ASUS\OneDrive\Dokumen\Projects\cv-banao
npm install
npm run dev
```

Then open the URL shown by Vite (normally `http://localhost:5173`).

## Current functionality

- Local signup and login state
- Four customizable resume templates
- Guided editor: personal details, experience, education, skills, and visual theme
- Live resume preview
- Local browser storage for account and multiple resume drafts
- Print / Save as PDF using the browser's standard print dialog

This standalone version stores data only in the browser. Connect it to an Express/MongoDB API later if you want real accounts, cross-device saving, image uploads, or subscription payments.
