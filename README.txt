STORE METERS TRACKING APP CHAKWAL - GitHub / APK

1. GitHub par naya repository banayein: store-meters-tracking-chakwal (Private).
2. Is zip ki saari files extract kar ke upload karein (Add file > Upload files).
   .github folder zip mein already hai (.github/workflows/apk.yml aur pages.yml). Upload ke waqt .github folder bhi upload karein.
   .github/workflows/apk.yml aur workflows_copy/apk.yml ka text paste karein.
3. Actions > Build APK > Run workflow. 5-8 minute baad Artifacts se
   store-meters-tracking-chakwal-apk download karein; andar app-debug.apk hai.
4. Phone mein install karein (Install unknown apps allow).

Google Sheet: google_sheet_script.gs ka code Apps Script mein lagayein (app ki Settings mein
'سیٹ اپ کا طریقہ' mein poora tareeqa likha hai).

NEW: index.html now has 7 tabs (Received, Assign/Issue, Replacement, Old Return, CC&B Entry, Return to RMS, Dashboard). Old fitter app kept as fitter-app-old.html.

GOOGLE SHEET: google_sheet_script.gs ko Apps Script mein paste karein (setup steps file ke upar likhe hain), KEY badlein, Web app deploy karein, phir app ke Settings (gear) mein URL aur KEY dalein.

ADMIN: Muhammad Jabran (PIN 112233) script mein fixed hai (google_sheet_script.gs: ADMIN_NAME, ADMIN_PIN). Baqi users Admin Tab 2 > Users se banata hai.
Google Sheet URL app mein default laga hua hai (core: DEFAULT_GS).

OFFLINE: GitHub Pages (Settings > Pages > Source: GitHub Actions) se link kholen, phone par Add to Home screen. Pehli baar net chahiye.
