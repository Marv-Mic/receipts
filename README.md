# Receipts

Android widget app: scan receipts, tag them Business or Personal, and upload them to Google Drive for the accountant projects to log.

- `android/` – the app. Pushing to `main` builds it and publishes `receipts.apk` to the **latest** release. The app updates itself from there.
- `script/Code.gs` – the Google Apps Script that receives uploads into Drive (`Receipts/Inbox`) and, each night, carries out the accountant's KEEP / DELETE lines from the "Receipts log" doc.
- `preview.html` – screen preview.
