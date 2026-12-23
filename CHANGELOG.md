# grants-config-water-management

## 0.14.0

### Minor Changes

- 02350d3: reporting config, add water-management-applications processor

## 0.13.0

### Minor Changes

- 5162907: Add a CSV download to the dedupe group page in cw.next.json. The group page line "View full application details: Online (opens in a new tab)" gets "or Download as a CSV" when both compare and csv are configured. The CSV has the same columns and rows as the Compare page.

  - The download link uses a conditional on $.csvHref, which the backend provides only when both csv and compare are configured. Without a csv block, the line stays as it was. The link has no download attribute, so that a user who can't have the file sees the page not found or access page.
  - The csv block configures the filename pattern, the case column heading, the fixed columns and the empty-cell value.
  - cw.json, and so prod, is unchanged.

  Deploy order:

  - Deploy fg-cw-backend and fg-cw-frontend FGP-1684 before this version reaches an environment running CONFIGURATION_VARIANT=next. Until then, the conditional hides the download link because the backend does not provide $.csvHref. With only fg-cw-backend deployed, the link appears but goes to page not found, so deploy fg-cw-frontend first or at the same time.
  - Releasing this version early is harmless until fg-cw-backend FGP-1684 is deployed: the backend keeps the csv block and the conditional evaluates to false, so no link appears. If this version is already out, deploy fg-cw-frontend before fg-cw-backend.

  Released as a minor so that existing water management cases pick up the change within the same major.

## 0.12.0

### Minor Changes

- 630648d: Add the Compare page to Application checks in cw.next.json, showing the applications for an SBI side by side, one column each. Withdrawn applications, and those with a withdrawal requested, are left out, as on the group page.

  - The group page gets the line "View full application details:" with an "Online (opens in a new tab)" link to the Compare page. The line shows only when the backend gives the page's address.
  - The Compare page shows the SBI, the business name and the number of applications, then each application's answers under Confirm your details, Project location, Water source, and Items and estimated cost. A question an application didn't answer shows "Not asked". A water source code missing from the lookup is shown as the raw code.
  - cw.json, and so prod, is unchanged.

  Deploy order:

  - Deploy fg-cw-backend and fg-cw-frontend FGP-1683 before this version reaches an environment running CONFIGURATION_VARIANT=next. Until fg-cw-backend is deployed, the group page there leaves the line out. With only fg-cw-backend deployed, the link goes to page not found.
  - fg-cw-backend FGP-1683 accepts the released 0.11.x versions, which have no compare block, so it can go out first.
  - Releasing this version early doesn't fail: the current fg-cw-backend also accepts it and keeps the compare block. The link appears and works once fg-cw-backend and fg-cw-frontend FGP-1683 are deployed, without a re-release.

  Released as a minor so that existing water management cases, which roll forward within the same major, pick up the change.

## 0.11.1

### Patch Changes

- 3004c1f: Select the business by its visible SBI label in the Water Management journey tests so sign-in works with both Defra ID stub picker formats.

## 0.11.0

### Minor Changes

- 25bba16: Move the Casework Application checks page into cw.next.json and add its group page there, so it is only shown in Casework environments running CONFIGURATION_VARIANT=next.

  - cw.json: remove the Application checks page added in 0.10.0. Prod, and environments without the variant, no longer show the Application checks tab.
  - cw.next.json: cw.json plus the Application checks page. The list's total grant value now uses the `money` format. Each SBI opens a group page showing its applications with Case ID, location, score, grant value, items, date and status. A water source code missing from the lookup is shown as the raw code.

  Deploy order:

  - Set CONFIGURATION_VARIANT=next on fg-cw-backend, and redeploy it, in each environment that should show Application checks before this version reaches it. fg-cw-backend chooses between cw.json and cw.next.json when it processes the version.
  - Release this before fg-cw-backend FGP-1680, which rejects the 0.10.0 cw.json because its Application checks page has no group block. The current fg-cw-backend accepts both files.
  - Until fg-cw-backend and fg-cw-frontend FGP-1680 are deployed, environments with the variant show the list's total grant value unformatted, and its SBI links show page not found.

  Released as a minor so that existing water management cases, which roll forward within the same major, pick up the change.

## 0.10.1

### Patch Changes

- 1840a4d: TGC-1944: score results page uses the common ApiInvocationTaskPageController

## 0.10.0

### Minor Changes

- 6d3ab38: Add the Application checks page to casework, listing SBIs with more than one application at application review.

## 0.9.6

### Patch Changes

- 0bfb9ee: grants-ui config, manage applications page, withdraw info

## 0.9.5

### Patch Changes

- f106a08: gas config, withdrawal capability, minor content change

## 0.9.4

### Patch Changes

- 3b96c49: Prod allow list should read 'prod' not 'production'

## 0.9.3

### Patch Changes

- 1539799: GRAN-204: Input validations and error message verifications. Also added some minor refactor to existing specs

## 0.9.2

### Patch Changes

- c52b4f1: grants-ui config, go-live, allow access in production

## 0.9.1

### Patch Changes

- 816f165: grants-ui/gas/cw configs, add withdrawn capability (attempt 6)

## 0.9.0

### Minor Changes

- 48331c6: grants-ui config, final content changes

## 0.8.56

### Patch Changes

- 5cead1d: gas config, add withdrawn capability (attempt 5)

## 0.8.55

### Patch Changes

- e60d2cf: gas config, add withdrawn capability (attempt 4)

## 0.8.54

### Patch Changes

- bf4ac3a: gas config, add withdrawn capability (attempt 3)

## 0.8.53

### Patch Changes

- dcbae4c: gas config, add withdrawn capability (attempt 2)

## 0.8.52

### Patch Changes

- 267ac88: gas config, add withdrawn capability

## 0.8.51

### Patch Changes

- 4e50139: GRAN-246: Create multiple applications page

## 0.8.50

### Patch Changes

- de81eaa: grants-ui config, error messages and input validation

## 0.8.49

### Patch Changes

- 4b5ec52: revert release-it script change

## 0.8.48

### Patch Changes

- fde5602: Possible fix for broken versioning

## 0.8.47

### Patch Changes

- 3c9a3e3: grants-ui and gas configs, changes required to enable new grants-ui features, also add projectLocatedDescription to gas
- 4d32607: Retry main test set, and sleep before attempting

## 0.8.46

### Patch Changes

- 06a618d: GRAN-315 - UAT: Text changes for full journey

## 0.8.45

### Patch Changes

- 186af16: grants-ui config, uat changes

## 0.8.44

### Patch Changes

- e320012: GRAN-153: Create GAS grant definition, GRAN-271: Apostrophes not displayed properly on CYA, GRAN-281: Application submitted page - replace start new application button, GRAN-311: Update logic on 'Crops you plan to irrigate' page

## 0.8.43

### Patch Changes

- 8589cea: Use distinct users in CI runs of tests

## 0.8.42

### Patch Changes

- 0088564: grants-ui config, crops page now exits whenever 'None..' is selected

## 0.8.41

### Patch Changes

- 4c8d3bb: gas config, top level schema and validation, minor fixes

## 0.8.40

### Patch Changes

- 7124328: gas config, top level schema and validation

## 0.8.39

### Patch Changes

- 6d12270: Extract out expected reference costs in journey tests

## 0.8.38

### Patch Changes

- 2e246c5: grants-ui config, link href updates

## 0.8.37

### Patch Changes

- e4b23dd: GRAN-273: Entering certain values causes unrounded number to break submission, GRAN-214: Capture Legal Status, Company Number & Charity Number, GRAN-283: Small text change to the: Your eligible project cost are too low to qualify for a grant, GRAN-284: Text correction to the Before you start page, GRAN-285: Small content change to Who can apply for this grant page, GRAN-286: Incorrect capitalisation on Before you Start page

## 0.8.36

### Patch Changes

- 3e10252: Fixing tests and shell script for running tests

## 0.8.35

### Patch Changes

- 2eb4fa0: grants-ui config, enable thousands separator, also minor content changes

## 0.8.34

### Patch Changes

- 5424853: TGC-1869 - Upgrade nodejs

## 0.8.33

### Patch Changes

- acb8ff2: Add multi-reservoir journey tests

## 0.8.32

### Patch Changes

- c21dc8a: fix matcher for score result to match scores in the 80's for application journey

## 0.8.31

### Patch Changes

- c48276b: GRAN-259 Test automation for updating grant estimation pages
- c48276b: updates for GRAN-259, GRAN-220 and GRAN-260

## 0.8.30

### Patch Changes

- 8b3cd39: grants-ui config, page url fixes, minor content changes

## 0.8.29

### Patch Changes

- 57fa75d: Update journey tests to cater for upcoming multi-reservoir spec

## 0.8.28

### Patch Changes

- c5d1782: grants-ui and gas configs, page urls fix, total grant to number

## 0.8.27

### Patch Changes

- 9f19cb5: grants-ui config, check your answers page

## 0.8.26

### Patch Changes

- b6c46eb: grants-ui config, update page urls

## 0.8.25

### Patch Changes

- e6fac95: grants-ui and gas configs, check your answers and print application pages, and remove integer check from gas config

## 0.8.24

### Patch Changes

- 91862c0: grants-ui config, before you start page

## 0.8.23

### Patch Changes

- 8c96004: grants-ui config, estimated grant page

## 0.8.22

### Patch Changes

- c34256c: grants-ui config, eligible organisation page

## 0.8.21

### Patch Changes

- 27231fd: grants-ui config, remove Confirm and continue buttons

## 0.8.20

### Patch Changes

- ece1fb6: grants-ui config, water source page

## 0.8.19

### Patch Changes

- 81c2a56: grants-ui config, application submitted page

## 0.8.18

### Patch Changes

- 28e48dc: grants-ui config, submit application page

## 0.8.17

### Patch Changes

- eb3c9ec: grants-ui config, abstraction licence pages

## 0.8.16

### Patch Changes

- 23a1edf: grants-ui config, map page, also update all links

## 0.8.15

### Patch Changes

- f7a326b: grants-ui config, score page

## 0.8.14

### Patch Changes

- 7757f47: grants-ui config, start date page

## 0.8.13

### Patch Changes

- 799b62e: grants-ui config, organisation type pages

## 0.8.12

### Patch Changes

- e008109: grants-ui config, abstraction licence pages

## 0.8.11

### Patch Changes

- a2e2ccb: grants-ui config, planning permission pages

## 0.8.10

### Patch Changes

- a7dc58c: grants-ui config, work started page updates

## 0.8.9

### Patch Changes

- 37ecb9b: grants-ui config, reference costs and print page display

## 0.8.8

### Patch Changes

- d809ae5: grants-ui config, crops page updates

## 0.8.7

### Patch Changes

- 7adf330: grants-ui config, collaboration page updates

## 0.8.6

### Patch Changes

- e1d2f49: grants-ui config, update costs to support multiple reservoirs

## 0.8.5

### Patch Changes

- 529e18b: grants-ui config, legal status changes, and confirm questions not lists

## 0.8.4

### Patch Changes

- 41b062b: grants-ui config, update all content ahead for final page tickets

## 0.8.3

### Patch Changes

- 8fdded5: grants-ui config, restructure journey to prepare for addition of multiple reservoirs, also other grants links added

## 0.8.2

### Patch Changes

- 1efa685: grants-ui config, exit page when landlord or water company aren't sharing the water

## 0.8.1

### Patch Changes

- 6d71737: Enable multiple Water Management applications per SBI.

## 0.8.0

### Minor Changes

- ab70943: add LocationValidateController, and minor content change

## 0.7.10

### Patch Changes

- 7d94f29: grants-ui config, update scoring questions

## 0.7.9

### Patch Changes

- 469b893: grants-ui config, fix disabled section when all questions answered

## 0.7.8

### Patch Changes

- ba8d84d: grants-ui config, UCD changes, fix total estimated grant

## 0.7.7

### Patch Changes

- 58053d7: Remove the water-management amendable position that names a phase rather than a position

## 0.7.6

### Patch Changes

- 32fe5be: grants-ui config, remove zero pence from monetary values

## 0.7.5

### Patch Changes

- 887f999: grants-ui config, UCD changes

## 0.7.4

### Patch Changes

- 4ff8fe2: grants-ui config, UCD changes, check answers and min grant not reached

## 0.7.3

### Patch Changes

- be1ff75: Fetch business references in query

## 0.7.2

### Patch Changes

- bac7532: Show business reference numbers

## 0.7.1

### Patch Changes

- d760d20: grants-ui config, UCD changes

## 0.7.0

### Minor Changes

- 6b6ed7f: Use BUSINESS_DETAILS permissions

## 0.6.4

### Patch Changes

- 0afa862: grants-ui config, save and continue buttons

## 0.6.3

### Patch Changes

- ceec6d3: grants-ui config, latest designs fix

## 0.6.2

### Patch Changes

- 8a6d10f: grants-ui config, latest designs fix

## 0.6.1

### Patch Changes

- 61c0cf5: grants-ui config, latest designs

## 0.6.0

### Minor Changes

- 740de08: Add CW definition, ensure GAS matches it

## 0.5.3

### Patch Changes

- ee1f94d: grants-ui config, temp costs update for UR

## 0.5.2

### Patch Changes

- f6e9389: grants-ui config, latest designs and scoring changes

## 0.5.1

### Patch Changes

- acaf9a1: Update grants-ui config, costs and minor change to contact and scoring

## 0.5.0

### Minor Changes

- 8f0a2ce: Update grants-ui config, use grants-scoring-api (via grants-ui service)

## 0.4.1

### Patch Changes

- fc68f4e: Permissions pages - copy change

## 0.4.0

### Minor Changes

- 917819b: Support new dervied state and additional sections features

## 0.3.1

### Patch Changes

- bde2219: Version bump to test ingestion process in grants-ui-backend

## 0.3.0

### Minor Changes

- 66dc538: Rename surveyLabel to shortName in config. Updated description.

## 0.2.40

### Patch Changes

- cbee2b4: Update claim permission page copy

## 0.2.39

### Patch Changes

- 1597306: Update grants-ui config, use score-result and estimated-cost controllers

## 0.2.38

### Patch Changes

- ae0bee6: Update grants-ui config, use score-result and estimated-cost controllers

## 0.2.37

### Patch Changes

- 711f2f0: Update grants-ui config, design changes 2

## 0.2.36

### Patch Changes

- 29d05fe: Update grants-ui config, design changes 1

## 0.2.35

### Patch Changes

- ffbe745: Update grants-ui config, design changes 1

## 0.2.34

### Patch Changes

- f9f10c8: Update grants-ui config, design changes 1

## 0.2.33

### Patch Changes

- 55277ae: Update grants-ui config, design changes 1

## 0.2.32

### Patch Changes

- d41ab54: Update grants-ui config, design changes 1

## 0.2.31

### Patch Changes

- 3b9273d: Update grants-ui config, design changes 1

## 0.2.30

### Patch Changes

- e50982b: Update grants-ui config, design changes 1

## 0.2.29

### Patch Changes

- 4f687c2: Update grants-ui config, design changes 1

## 0.2.28

### Patch Changes

- a38f1cb: Update grants-ui config, design changes 1

## 0.2.27

### Patch Changes

- a9b9ba5: Update grants-ui config, minor improvements 5

## 0.2.26

### Patch Changes

- 9057f95: Update grants-ui config, minor improvements 4

## 0.2.25

### Patch Changes

- 1c51baf: Update grants-ui config, minor improvements 3

## 0.2.24

### Patch Changes

- df67755: Update grants-ui config, minor improvements 2

## 0.2.23

### Patch Changes

- 44dc38d: Add gas config, minimum

## 0.2.22

### Patch Changes

- bb8cb46: Update grants-ui config, minor improvements 1

## 0.2.21

### Patch Changes

- 2481db1: Update grants-ui config, value lookup

## 0.2.20

### Patch Changes

- 7a4e405: Update grants-ui config, value lookup

## 0.2.19

### Patch Changes

- 6a3c7ee: Update grants-ui config, value lookup

## 0.2.18

### Patch Changes

- 7dfd7ab: Update grants-ui config, value lookup

## 0.2.17

### Patch Changes

- a8f0b67: Update grants-ui config, value lookup

## 0.2.16

### Patch Changes

- 0a6fc8f: Update grants-ui config, value lookup

## 0.2.15

### Patch Changes

- 61d8ef3: Update grants-ui config, value lookup

## 0.2.14

### Patch Changes

- 1bbe75c: Update grants-ui config, value lookup

## 0.2.13

### Patch Changes

- 4ddc9e9: Update grants-ui config, summary section

## 0.2.12

### Patch Changes

- 7e0960f: Update grants-ui config, submit-your-application section

## 0.2.11

### Patch Changes

- 60df729: Update grants-ui config, submit-your-application section

## 0.2.10

### Patch Changes

- e381526: Update grants-ui config, costs-and-timescales section

## 0.2.9

### Patch Changes

- 8396be0: Update grants-ui config, project-details section

## 0.2.8

### Patch Changes

- b50e7ac: Update grants-ui config, check-before-you-start section TEMP

## 0.2.7

### Patch Changes

- 67a03d5: pdate grants-ui config, check-before-you-start section fix

## 0.2.6

### Patch Changes

- 719ec7e: update grants-ui config, check-before-you-start section fix

## 0.2.5

### Patch Changes

- 55fee6b: update grants-ui config, check-before-you-start section fix

## 0.2.4

### Patch Changes

- ae91a64: update grants-ui config, check-before-you-start section

## 0.2.3

### Patch Changes

- 99632a3: update grants-ui config, conditions fix

## 0.2.2

### Patch Changes

- b122732: update grants-ui config, duplicate ids fix

## 0.2.1

### Patch Changes

- a43d55e: grants-ui config, add allow list

## 0.2.0

### Minor Changes

- 372fef9: add basic grants-ui config, remove temp config

## 0.1.1

### Patch Changes

- eb1703a: temp change to test grant config works

## 0.1.0

### Minor Changes

- 0a19c12: Add grant configuration support to the repository
