---
'grants-config-water-management': minor
---

Move the Casework Application checks page into cw.next.json and add its group page there, so it is only shown in Casework environments running CONFIGURATION_VARIANT=next.

- cw.json: remove the Application checks page added in 0.10.0. Prod, and environments without the variant, no longer show the Application checks tab.
- cw.next.json: cw.json plus the Application checks page. The list's total grant value now uses the `money` format. Each SBI opens a group page showing its applications with Case ID, location, score, grant value, items, date and status. A water source code missing from the lookup is shown as the raw code.

Deploy order:

- Set CONFIGURATION_VARIANT=next on fg-cw-backend, and redeploy it, in each environment that should show Application checks before this version reaches it. fg-cw-backend chooses between cw.json and cw.next.json when it processes the version.
- Release this before fg-cw-backend FGP-1680, which rejects the 0.10.0 cw.json because its Application checks page has no group block. The current fg-cw-backend accepts both files.
- Until fg-cw-backend and fg-cw-frontend FGP-1680 are deployed, environments with the variant show the list's total grant value unformatted, and its SBI links show page not found.

Released as a minor so that existing water management cases, which roll forward within the same major, pick up the change.
