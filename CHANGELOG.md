# grants-config-example-grants

## 3.32.7

### Patch Changes

- d1a5391: Add the example grant with document upload, which uploads supporting documents through the Single Front Door (SFD). It is allowed in dev only, for testing the SFD document upload proof of concept (TGC-1978).

## 3.32.6

### Patch Changes

- 2ac17d7: Send the agreement offer email when a Pigs Might Fly caseworker confirms the agreement is sent, in the next config only (`cw.next.json`). The email goes to the business (SBI) through the grants comms orchestrator, with the case reference and grant name for the template and the person's name left for the orchestrator to fill.

## 3.32.5

### Patch Changes

- f8fe466: Refuse duplicate parcels, the same action twice on one parcel, and actions or capital items on parcels that are not in the application, in the example grant with requirements. Give the action and capital item questions their own field names, so a blank answer shows its error on the page.

## 3.32.4

### Patch Changes

- 24549c6: Show paragraphs and bullet points in the example grant agreement's requirement tables, and show the capital items evidence link as plain text.

## 3.32.3

### Patch Changes

- f5ca919: Add an applicant journey to the example grant with requirements.

## 3.32.2

### Patch Changes

- b0edf7b: Group the example grant agreement's prescriptions and capital item specifications under one heading per category, order them by code number and parcel, and fix the spacing after the capital items evidence link.

## 3.32.1

### Patch Changes

- 35181d6: Redeploy example-grant-with-requirements

## 3.32.0

### Minor Changes

- 41f202a: Add the draft-first example grant with requirements, which seeds tailorable agreement requirements into a draft agreement before it is offered. Every requirement change asks for a mandatory reason.

## 3.31.2

### Patch Changes

- 4d5291a: Delete dummy file

## 3.31.1

### Patch Changes

- 7a10a0c: TGC-1873 - Fix support email in example grants

## 3.31.0

### Minor Changes

- 8f66f4f: Configure ROLE_PMF_ADMIN as the Caseworking role required to administer Pigs Might Fly in Grants Platform Administration.

## 3.30.1

### Patch Changes

- 225af8e: Trigger a version to check realignment

## 3.30.0

### Minor Changes

- fbc2149: update example-whitelist config, move allowlist data to app-config

## 3.29.1

### Patch Changes

- 16b7da7: Remove the pigs-might-fly amendable position for a status that does not exist
- 21a8694: Remove CRNs from existing allowlist

## 3.29.0

### Minor Changes

- 5a80bcf: Add example-grant-with-closed-window to exercise the application window closed flow

## 3.28.0

### Minor Changes

- 9526fde: Enable HEF1 on example-grant-with-map

## 3.27.1

### Patch Changes

- 0c36ab6: Permissions pages - copy change

## 3.27.0

### Minor Changes

- 23ec5bd: Enable WBD1 for example-grant-with-map

## 3.26.1

### Patch Changes

- 0c36ab6: Update claim permission page copy

## 3.26.0

### Minor Changes

- 1dafd66: sdfsf

## 3.25.0

### Minor Changes

- 1dafd66: v4

## 3.24.0

### Minor Changes

- 1dafd66: v4

## 3.23.0

### Minor Changes

- 1dafd66: varinat

## 3.22.0

### Minor Changes

- 1dafd66: variant 3

## 3.21.0

### Minor Changes

- d8259f9: version

## 3.20.1

### Patch Changes

- 538ef12: updating variant

## 3.20.0

### Minor Changes

- 8cb2636: testing variant

## 3.19.0

### Minor Changes

- 206c939: adding variant version

## 3.18.1

### Patch Changes

- 5ad2961: TGC-1634: Configure consent guidance links for the example map select-actions page.

## 3.18.0

### Minor Changes

- 0e3d4f9: Update check-details to use new config.rpaDetails component

## 3.17.1

### Patch Changes

- ffbbb2d: Remove obsolete schema file

## 3.17.0

### Minor Changes

- 4ac02d2: Multiple claims

## 3.16.3

### Patch Changes

- 957b3eb: Migrate every Pigs Might Fly agreement page to explicit component trees.

## 3.16.2

### Patch Changes

- 0e95f6c: Show the PMF agreement end date in the casework agreement summary.

## 3.16.1

### Patch Changes

- ed1f1cf: Fix the Pigs Might Fly return-to-customer redirect to load the configured check answers page.

## 3.16.0

### Minor Changes

- 4a0670c: FGP-1369 move PMF payment configuration from `gas/agreement.json` to `gas/payment.json`.

## 3.15.0

### Minor Changes

- fdb7a26: Claims permissions

## 3.14.2

### Patch Changes

- b81bfa4: Enable the land and actions payment summary flow in example-grant-with-map

## 3.14.1

### Patch Changes

- c88ec83: Move the example agreement action page outside its validation rules.

## 3.14.0

### Minor Changes

- e7a11fe: Add the Pigs Might Fly termination workflow, Agreement transition, and terminated content.

## 3.13.0

### Minor Changes

- 4e85846: Add the Pigs Might Fly return to customer workflow, Agreement cancellation transition, and cancelled content.

## 3.12.0

### Minor Changes

- 4998a36: Add the Pigs Might Fly withdrawal workflow, Agreement transition, and terminal content.

## 3.11.1

### Patch Changes

- a326f75: Republish the Pigs Might Fly Agreement definition

## 3.11.0

### Minor Changes

- 70bc5b5: Add the Pigs Might Fly Agreement definition

## 3.10.0

### Minor Changes

- 0461c9b: Survey config

## 3.9.0

### Minor Changes

- d5c650f: Claims journey with payment strategy

## 3.8.0

### Minor Changes

- 7322be1: Example claims journey

## 3.7.0

### Minor Changes

- b341978: Claims journey and confirmation config at page-level

## 3.6.0

### Minor Changes

- 7d0487a: add input values to pmf

## 3.5.3

### Patch Changes

- 913af4e: Fix the Pigs Might Fly caseworking received date.

## 3.5.2

### Patch Changes

- bf9d598: Align the Pigs Might Fly caseworking and GAS configuration with the agreement flow.

## 3.5.1

### Patch Changes

- 7829696: Fix PMF task status options for Case Working.

## 3.5.0

### Minor Changes

- bd9547b: Switch to new select actions controller

## 3.4.0

### Minor Changes

- 17d2aaf: rename status to value for grant tasks

## 3.3.0

### Minor Changes

- 309785f: Add enabledLandActions and preSubmission rules to example-grant-with-map

## 3.2.0

### Minor Changes

- 97ce20b: Add phase to grants-ui example-grant-with-auth

## 3.1.1

### Patch Changes

- 56a273e: sync pmf to show config version infor on application tab

## 3.1.0

### Minor Changes

- de262f1: pmf latest

## 3.0.0

### Major Changes

- 915f31b: Test major version increment

## 2.5.0

### Minor Changes

- 189b651: Minor version increment test

## 2.4.1

### Patch Changes

- 0c36f00: Patch test

## 2.4.0

### Minor Changes

- e070ea2: Add allowlist.yaml for all grants - default to allowAll, no prod

## 2.3.8

### Patch Changes

- 9f1ebe0: Remove whitelist env var references

## 2.3.7

### Patch Changes

- 040f9ce: Patch update for testing

## 2.3.6

### Patch Changes

- b8d2a56: Undo demo content update

## 2.3.5

### Patch Changes

- 784b419: Added some new content for the grants showcase

## 2.3.4

### Patch Changes

- 0738e54: Undo the demo text

## 2.3.3

### Patch Changes

- 00b9c26: Add some new copy for demo run through

## 2.3.2

### Patch Changes

- 9409f2c: Extend example-whitelist allow list in Dev

## 2.3.1

### Patch Changes

- a7e0b13: updating spelling error

## 2.3.0

### Minor Changes

- 3486028: Minor wording change for testing

## 2.2.0

### Minor Changes

- 062e714: adding version

## 2.1.0

### Minor Changes

- 3ec32b5: Added devMode to example grants with map

## 2.0.2

### Patch Changes

- 0e512de: update check-answers controller

## 2.0.1

### Patch Changes

- 59e964a: changed to 2.0.1

## 2.0.0

### Major Changes

- 10dfbf5: testing 2.0.0

## 1.3.5

### Patch Changes

- 3f5f941: Update pigs-might-fly CW test label.

## 1.3.4

### Patch Changes

- 86520ee: Update pigs-might-fly configuration for Config Broker testing

## 1.3.3

### Patch Changes

- c3a4f75: Add missing pigs-might-fly permissions config section

## 1.3.2

### Patch Changes

- bf08274: Add allowlist for example-whitelist

## 1.3.1

### Patch Changes

- f329793: Add exclusion path for print submitted application page

## 1.3.0

### Minor Changes

- 7c27901: Add print submitted application page

## 1.2.0

### Minor Changes

- 45b7089: Add notification banner to example-grant-with-auth

## 1.1.0

### Minor Changes

- 521f06c: Add confirmation page

## 1.0.0

### Major Changes

- 7d2f9d7: Migrate example grants to config broker

## 0.8.0

### Minor Changes

- c9d6ee4: Add confirmation page

## 0.7.0

### Minor Changes

- f355bf8: feat(GRAN-8): import configuration from old config repo

## 0.6.0

## Below is copied in from the old config repo, see: https://github.com/DEFRA/grant-config-example-grants

## 0.6.0

### Minor Changes

- 95efabd: Add landing page example

## 0.5.0

### Minor Changes

- ab59005: Move view permission to config

## 0.4.0

### Minor Changes

- 5c0eb11: Add configurable page-level permissions for grant applications, including amend, submit and view-only access rules

## 0.3.8

### Patch Changes

- 383a3fb: Add permissions.enforce = false

## 0.3.7

### Patch Changes

- 87435f4: Make `projectDescription` required in example-grant-with-auth to match the GAS schema. Leaving it blank previously caused a 400 on submission (`projectDescription must be string`). Adds an `Enter a project description` validation message and drops the misleading "Optional." hint.

## 0.3.7

### Patch Changes

- TGC-1372: Make `projectDescription` required in example-grant-with-auth to match the GAS schema. Leaving it blank previously caused a 400 on submission (`projectDescription must be string`). Adds an `Enter a project description` validation message and drops the misleading "Optional." hint.

## 0.3.6

### Patch Changes

- 68e6c95: Allow null for hiddenField in example-grant-with-auth submission schema (form declares `required: false` with no default), and sync gas.json with the PR #862 field set so the GAS-side schema matches the deployed form.

## 0.3.5

### Patch Changes

- 82c6f98: Update example-grant-with-auth submission schema

## 0.3.4

### Patch Changes

- ec77476: Update example-grant-with-auth yaml for TGC-1097

## 0.3.3

### Patch Changes

- e2bca39: Fixing some auto format issues with yaml file

## 0.3.2

### Patch Changes

- a5db410: Tolerate CPH errors when fetching business details

## 0.3.1

### Patch Changes

- 4c2e952: Minor change to example-grant-with-auth. plus run acceptance tests when config changes

## 0.3.0

### Minor Changes

- d60682d: Add details page to example-grant-with-auth

## 0.2.2

### Patch Changes

- dab1d19: Add an estimated PMF submission schema

## 0.2.1

### Patch Changes

- b897b88: Add hotfix release mechanism and instructions

## 0.2.0

### Minor Changes

- 2e6d37c: Add validation config for example-grant-with-auth

## 0.1.0

### Minor Changes

- 20a18e8: Add some gas config and rename pigs-might-fly

## 0.0.9

### Patch Changes

- d2bb049: Enable protected workflow on repo

## 0.0.8

### Patch Changes

- 164ee43: Update example configs. Remove dummy file added for demo

## 0.0.7

### Patch Changes

- d81b727: Add new config for demo

## 0.0.6

### Patch Changes

- 28a0015: Remove the example added for demo

## 0.0.5

### Patch Changes

- 0333f99: Just an eample

## 0.0.4

### Patch Changes

- 5bd1734: Update release name to make it a bit simpler

## 0.0.3

### Patch Changes

- db7a762: Add missing script that allows version publish to happen

## 0.0.2

### Patch Changes

- 8b6d4f3: Adding helper setup
