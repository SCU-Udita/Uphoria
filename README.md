# Uphoria 2026

Public front door for the Uphoria 2026 inter-complex sports tournament app (11–13 Dec, Udita).

- Register: https://raj0023.github.io/uphoria/
- Organisers: https://raj0023.github.io/uphoria/?p=staff
- Live results: https://raj0023.github.io/uphoria/?p=results

This page is built from `app/Index.html` in the app folder (`node tools/frontdoor.js`). It talks to the Google Apps Script app without Google sign-in cookies, which avoids Google's "Sorry, unable to open the file at present" error on phones signed in to several Google accounts.
