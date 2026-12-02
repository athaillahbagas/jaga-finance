# JAGA Finance

Financial planning dashboard for JAGA AI. The standalone `index.html` contains the full application and reviewed data snapshot; no backend or external scripts are needed.

## Contents

- Indicative pricing and proposed funding allocation
- Fleet cost calculator with optional hypothetical monthly fleet benefit
- Production cost and budget reconciliation
- Assumption register and source inspection

## Evidence boundaries

The snapshot was assembled on 3 December 2026 WIB. Prices and cost estimates are planning inputs, not proven willingness to pay or achieved savings. The estimated 70-unit production batch exceeds its proposed allocation by Rp29.44M; this describes a budget gap, not secured funding. The legacy billing model is shown only as historical reference because its sales timing differs from the current roadmap. Customer cost estimates exclude applicable tax, shipping, installation and other unconfirmed charges; those charges are not asserted to be waived.

## Hosting

Publish the `main` branch root with GitHub Pages. `.nojekyll` preserves the static application. Hosting and repository visibility are separate settings: a private repository does not imply a private Pages site.

Scenario and presentation changes are local to each visitor browser. This is a snapshot, not a live connection to Google Sheets.

## Verification

Six financial arithmetic tests and authored-code checks passed. Local browser review covered all four tabs, mobile and desktop layouts, light and dark themes, calculator inputs and reset, and source inspection. The 3 December UI revision simplifies Overview without changing financial inputs, formulas or provenance. A successful build alone does not establish a working deployment; public availability is verified after deployment.
