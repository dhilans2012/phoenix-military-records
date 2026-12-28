# VALOR — Veterans' Archival Linkage and Operational Reconstruction

In July 1973, a fire at the National Personnel Records Center (NPRC) in Overland, Missouri destroyed 16 to 18 million Official Military Personnel Files. **VALOR** helps families, veterans, and researchers reconnect with lost World War II service stories by searching and probabilistically linking surviving U.S. National Archives collections — completely privately inside your browser.

## What's Inside

- **9,199,223** name-indexed U.S. Army WWII Enlistment records ([NARA NAID 1263923](https://catalog.archives.gov/id/1263923)), sharded alphabetically (`index/A.js` – `index/Z.js`)
- **143,374** WWII Prisoners of War & Internee records ([NARA NAID 1263907](https://catalog.archives.gov/id/1263907))
- **Client-side Probabilistic Record Linkage (`VALOR v2`)**: Logistic regression and Naive Bayes models trained across 18 states and evaluated out-of-sample across 31 held-out jurisdictions: 30 states and Washington, D.C. — with military service numbers strictly withheld during ranking and used only for independent verification.
- **Private by Design**: All searches, matching, and model refitting run 100% locally in your browser with zero external tracking.

## Quick Start

Open `index.html` (or `VALOR.html`) in Chrome, Edge, or Safari, or enable **GitHub Pages** on this repository (`Settings → Pages → Branch: main / root`) to share a live public URL with friends and family for free.

## Disclaimer

VALOR is an independent student research project built on publicly accessible U.S. National Archives electronic records. Suggested links are preliminary research leads intended for human verification and do not certify official military service, 1973 fire loss, or VA benefit eligibility. Never enter a Social Security number or VA claim number.
