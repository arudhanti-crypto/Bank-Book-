# Bank Book & Expenses — Android project

Bilingual (English/Gujarati), INR-only, offline-first bank book and personal expense tracker.

## Features
- Income, expense, deposit and withdrawal entries
- Cash, Bank and UPI account labels
- Live balance, income and expense totals
- Searchable transaction history; delete entries
- Monthly summary
- JSON backup/restore and CSV export
- Local device storage only; no account login or network permission

## Build the APK
This workspace does not have the Android SDK or Gradle installed, so it cannot produce or sign an APK here. To build the installable APK:
1. Install Android Studio on a computer.
2. Open this `BankBookExpenses` folder in Android Studio.
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio creates the debug APK under `app/build/outputs/apk/debug/app-debug.apk`.

For a release APK, use **Build → Generate Signed Bundle / APK** and create a signing key. Keep that key private and backed up.

## Data and privacy
Transactions are stored locally in the app's WebView storage. There is no cloud sync. Export a JSON backup regularly. Uninstalling the app or clearing its data may erase the ledger. This app is a personal record-keeping tool and does not connect to a bank or verify balances.
