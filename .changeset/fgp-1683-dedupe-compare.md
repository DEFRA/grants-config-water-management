---
'grants-config-water-management': minor
---

Add the Compare page to Application checks in cw.next.json, showing the applications for an SBI side by side, one column each. Withdrawn applications, and those with a withdrawal requested, are left out, as on the group page.

- The group page gets the line "View full application details:" with an "Online (opens in a new tab)" link to the Compare page. The line shows only when the backend gives the page's address.
- The Compare page shows the SBI, the business name and the number of applications, then each application's answers under Confirm your details, Project location, Water source, and Items and estimated cost. A question an application didn't answer shows "Not asked". A water source code missing from the lookup is shown as the raw code.
- cw.json, and so prod, is unchanged.

Deploy order:

- Deploy fg-cw-backend and fg-cw-frontend FGP-1683 before this version reaches an environment running CONFIGURATION_VARIANT=next. Until fg-cw-backend is deployed, the group page there leaves the line out. With only fg-cw-backend deployed, the link goes to page not found.
- fg-cw-backend FGP-1683 accepts the released 0.11.x versions, which have no compare block, so it can go out first.
- Releasing this version early doesn't fail: the current fg-cw-backend also accepts it and keeps the compare block. The link appears and works once fg-cw-backend and fg-cw-frontend FGP-1683 are deployed, without a re-release.

Released as a minor so that existing water management cases, which roll forward within the same major, pick up the change.
