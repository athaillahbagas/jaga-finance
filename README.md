# JAGA Finance

Financial planning dashboard for JAGA AI. The public `index.html` contains the application and reviewed data snapshot. Charts use a pinned chart library from the runtime's CDN; there is no live Google Sheets connection.

## Contents

- Indicative pricing and proposed funding allocation
- Fleet cost calculator with optional hypothetical monthly fleet benefit
- Production cost and budget reconciliation
- Assumption register and source inspection

## Evidence boundaries

The snapshot was assembled on 3 December 2026 WIB. Prices and cost estimates are planning inputs, not proven willingness to pay or achieved savings. If 70 units use the reviewed 4G BOM, estimated production exceeds the proposed allocation by Rp29.44M. The proceeds plan still mentions Wi-Fi dongles, so connectivity and the final BOM need alignment. This is a conditional budget gap, not secured funding. The legacy billing model is shown only as historical reference because its sales timing differs from the current roadmap. Customer cost estimates exclude applicable tax, shipping, installation and other unconfirmed charges; those charges are not asserted to be waived.

## Hosting

Publish the `main` branch root with GitHub Pages. `.nojekyll` preserves the static application. Hosting and repository visibility are separate settings: a private repository does not imply a private Pages site.

Scenario and presentation changes are local to each visitor browser. This is a snapshot, not a live connection to Google Sheets.

The public viewer provides visible Light/Dark controls and source inspection. ChatGPT authoring and publication controls are omitted for jury use.

## Verification

Six financial arithmetic tests and authored-code checks passed. Local browser review covered all four tabs, mobile and desktop layouts, light and dark themes, calculator inputs and reset, and source inspection. The 3 December UI revision simplifies Overview without changing financial amounts or formulas; source-comparison notes and provenance were expanded. A successful build alone does not establish a working deployment; public availability is verified after deployment.
