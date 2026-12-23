---
'grants-config-water-management': minor
---

Add a CSV download to the dedupe group page in cw.next.json. The group page line "View full application details: Online (opens in a new tab)" gets "or Download as a CSV" when both compare and csv are configured. The CSV has the same columns and rows as the Compare page.

- The download link uses a conditional on $.csvHref, which the backend provides only when both csv and compare are configured. Without a csv block, the line stays as it was. The link has no download attribute, so that a user who can't have the file sees the page not found or access page.
- The csv block configures the filename pattern, the case column heading, the fixed columns and the empty-cell value.
- cw.json, and so prod, is unchanged.

Deploy order:

- Deploy fg-cw-backend and fg-cw-frontend FGP-1684 before this version reaches an environment running CONFIGURATION_VARIANT=next. Until then, the conditional hides the download link because the backend does not provide $.csvHref. With only fg-cw-backend deployed, the link appears but goes to page not found, so deploy fg-cw-frontend first or at the same time.
- Releasing this version early is harmless until fg-cw-backend FGP-1684 is deployed: the backend keeps the csv block and the conditional evaluates to false, so no link appears. If this version is already out, deploy fg-cw-frontend before fg-cw-backend.

Released as a minor so that existing water management cases pick up the change within the same major.
