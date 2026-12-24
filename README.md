# Chunari The Ethnic Store — Windows Desktop POS (v10 Final)

Offline-first Windows desktop billing & ledger application built with Electron, React, Vite, and Tailwind CSS.

## What Was Fixed in v10 (`v1.8.0`)
- **Bottom Feed Fix:** Appends extra blank lines and `ESC d 5` feed pulses on raw `COM4` ESC/POS writes, plus `22mm` bottom print padding and a taller preview spacer so the Google Review QR clears the tear edge automatically.
- **APK-Matched Receipt Formatting:** Keeps the 48mm / 32-column layout, solid `====` / `----` dividers, header order, non-splitting phone lines, full `DISCOUNT (X%)` label, and hardware `GS ( k` QR codes.
- **Data Safety:** Upgrading over an earlier build preserves all existing bills, customer contacts, and ledgers inside `C:\ChunariEthnicStore\`.
