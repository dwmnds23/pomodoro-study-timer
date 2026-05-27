# focus. — Pomodoro Study Tracker

Ένα minimal Pomodoro web app για διάβασμα, με ημερολόγιο και ημερήσιους στόχους ωρών.

## Λειτουργίες

- **Pomodoro timer**: ρυθμιζόμενη διάρκεια session (default 50') και break (default 10').
- **Αυτόματη εναλλαγή**: session → break → session → break ... μέχρι να πατήσεις Pause.
- **Ειδοποιήσεις**: ηχητική (καμπανάκι) + οπτική (flash + toast + browser notification αν το επιτρέψεις).
- **Pause / Restart / Skip**: πλήρης έλεγχος.
- **Ημερήσιος στόχος ωρών**: με progress bar και badge.
- **Ημερολόγιο**:
  - 🟢 Πράσινο — πέτυχες τον στόχο
  - 🔴 Κόκκινο — έβαλες στόχο και δεν τον πέτυχες
  - 🟠 Πορτοκαλί — διάβασες χωρίς στόχο
- **Custom day-start**: η μέρα «αλλάζει» στις 06:00 (ρυθμίσιμο), ώστε νυχτερινό διάβασμα μετά τα μεσάνυχτα να μετράει στη σωστή μέρα.
- **Streak & εβδομαδιαίο σύνολο** ως bonus stats.
- **Shortcuts**: `Space` start/pause, `R` restart.

## Αποθήκευση

Όλα τα δεδομένα αποθηκεύονται **τοπικά στο browser σου** (localStorage). Δεν φεύγει τίποτα στο internet.
Αν καθαρίσεις τα browser data ή αλλάξεις browser, χάνεις το ιστορικό.

## Deploy στο GitHub Pages

1. Φτιάξε νέο public repo στο GitHub (π.χ. `focus-pomodoro`).
2. Ανέβασε το `index.html` στο root του repo.
3. Πήγαινε **Settings → Pages**.
4. Στο **Source** διάλεξε `Deploy from a branch` → `main` → `/ (root)` → Save.
5. Σε 1–2 λεπτά θα είναι ζωντανό στο `https://<username>.github.io/focus-pomodoro/`.

## Local χρήση

Απλά ανοίγεις το `index.html` με διπλό κλικ. Δεν χρειάζεται build, server, τίποτα.

## Tech

Pure HTML/CSS/JS σε ένα αρχείο. Καμιά εξάρτηση πέρα από Google Fonts (Fraunces, Inter, JetBrains Mono).
