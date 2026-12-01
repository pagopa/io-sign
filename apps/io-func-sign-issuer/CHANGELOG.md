# io-func-sign-issuer

## 1.13.5

### Patch Changes

- 2667ad2: Remove the application Storage connection string from the Azure app settings
  now that managed identity is in use, and drop the temporary client creation
  logs, preserving local connection-string authentication.
- Updated dependencies [2667ad2]
  - @io-sign/io-sign@1.14.3

## 1.13.4

### Patch Changes

- 5220129: Support managed identity for application storage while retaining connection
  strings for local development and safe migration.
- Updated dependencies [5220129]
  - @io-sign/io-sign@1.14.2

## 1.13.3

### Patch Changes

- 64aa47a: Require only the Cosmos DB credentials for the selected authentication mode,
  allowing Azure connection string settings to be removed while preserving local
  connection-string authentication.
- Updated dependencies [64aa47a]
  - @io-sign/io-sign@1.14.1

## 1.13.2

### Patch Changes

- 6d64bfb: cosmos with rbac

## 1.13.1

### Patch Changes

- 0fb4ebd: update the Node version to resolve the CVE

## 1.13.0

### Minor Changes

- 2d9d480: getSignerByFiscalCode now enforces the issuer's access control by calling the backoffice API, instead of relying on the APIM policy

## 1.12.0

### Minor Changes

- a301e5b: add API to manually send the outcome notification (SIGNED/REJECTED) of a signature request

### Patch Changes

- Updated dependencies [a301e5b]
  - @io-sign/io-sign@1.14.0

## 1.11.1

### Patch Changes

- 7703ec4: Update DocumentMetadata title minLength on openapi specs

## 1.11.0

### Minor Changes

- 986b50d: Make completed signature handling idempotent

## 1.10.8

### Patch Changes

- c4973e3: reject signature requests whose expires_at is more than 90 days from now

## 1.10.7

### Patch Changes

- 8dcacc3: track the messageId of the outcome notification (SIGNED/REJECTED) sent when a signature request is closed
- Updated dependencies [8dcacc3]
  - @io-sign/io-sign@1.13.3

## 1.10.6

### Patch Changes

- 491bcda: add error log in getProfile
- Updated dependencies [491bcda]
  - @io-sign/io-sign@1.13.2

## 1.10.5

### Patch Changes

- 6530999: add logs for sendNotification

## 1.10.4

### Patch Changes

- 6eab569: validate expiry date when moving a signature request to READY

## 1.10.3

### Patch Changes

- 533893f: Fix DOCUMENT_UPLOADED and DOCUMENT_REJECTED event ingestion

## 1.10.2

### Patch Changes

- 25d222e: chore: remove dead analytics/billing env vars
- Updated dependencies [25d222e]
  - @io-sign/io-sign@1.13.1

## 1.10.1

### Patch Changes

- Updated dependencies [238c349]
  - @io-sign/io-sign@1.13.0

## 1.10.0

### Minor Changes

- 1bf4b00: Route all issuer events through the sign-events pipeline

## 1.9.0

### Minor Changes

- ca6a9af: Switch createSignatureRequest ingestion from analytics to sign-events

### Patch Changes

- Updated dependencies [ca6a9af]
  - @io-sign/io-sign@1.12.0

## 1.8.6

### Patch Changes

- Updated dependencies [3efa723]
  - @io-sign/io-sign@1.11.7

## 1.8.5

### Patch Changes

- 71e189a: Bump zod to v4 and typescript to v5
- Updated dependencies [71e189a]
  - @io-sign/io-sign@1.11.6

## 1.8.4

### Patch Changes

- 4f0a261: remove weu storage account

## 1.8.3

### Patch Changes

- 6f1df85: remove migration kit for signed documents

## 1.8.2

### Patch Changes

- Updated dependencies [4fe50c8]
  - @io-sign/io-sign@1.11.5

## 1.8.1

### Patch Changes

- Updated dependencies [92fcb86]
  - @io-sign/io-sign@1.11.4

## 1.8.0

### Minor Changes

- 7aaf2b5: upgrade issuer-func to Node v24

## 1.7.6

### Patch Changes

- 3ba69fe: update undici

## 1.7.5

### Patch Changes

- 4f93ddf: update vitest

## 1.7.4

### Patch Changes

- ea166f3: migrate monorepo task runner from turbo to nx

## 1.7.3

### Patch Changes

- a690703: remove eventhub weu write
- Updated dependencies [a690703]
  - @io-sign/io-sign@1.11.3

## 1.7.2

### Patch Changes

- 5bc7f29: Update ko notification copy
- f94aed0: Fix default message subject trimming to 120 chars
- Updated dependencies [f94aed0]
  - @io-sign/io-sign@1.11.2

## 1.7.1

### Patch Changes

- Updated dependencies [7d06e13]
- Updated dependencies [949644b]
  - @io-sign/io-sign@1.11.1

## 1.7.0

### Minor Changes

- 1f70112: Removed and replaced deprecated symbols

### Patch Changes

- Updated dependencies [1f70112]
  - @io-sign/io-sign@1.11.0

## 1.6.3

### Patch Changes

- e396bf2: remove health check QTSP test and move Selfcare health check event hub from issuer to backoffice

## 1.6.2

### Patch Changes

- 7a1dc41: remove unused code and cosmos db query

## 1.6.1

### Patch Changes

- 21f0dee: Update user's request to sign message copy

## 1.6.0

### Minor Changes

- bcbd02c: send event to Event Hub in ITN and WEU

### Patch Changes

- Updated dependencies [bcbd02c]
  - @io-sign/io-sign@1.10.0

## 1.5.0

### Minor Changes

- 7b64d31: switch traffic to itn signed documents container with weu fallback

### Patch Changes

- Updated dependencies [7b64d31]
  - @io-sign/io-sign@1.9.0

## 1.4.0

### Minor Changes

- fb57d04: add a method to truncate the message subject if it is longer than 121 characters

### Patch Changes

- Updated dependencies [fb57d04]
  - @io-sign/io-sign@1.8.0

## 1.3.0

### Minor Changes

- 2593e4c: Switch validated-documents container to ITN with migration-kit

### Patch Changes

- Updated dependencies [2593e4c]
  - @io-sign/io-sign@1.7.0

## 1.2.3

### Patch Changes

- 82c8a1b: Removing uploaded-document WEU trigger

## 1.2.2

### Patch Changes

- c81b660: Init switch to ITN for uploaded-documents with double trigger (WEU - ITN)

## 1.2.1

### Patch Changes

- 328517a: switch write/read on queue in itn

## 1.2.0

### Minor Changes

- 576e2b0: Upgrade to Node.js v22

## 1.1.2

### Patch Changes

- 0f28a30: fix app insight init
- Updated dependencies [0f28a30]
  - @io-sign/io-sign@1.6.3

## 1.1.1

### Patch Changes

- ffb44c4: Update user notifications copy

## 1.1.0

### Minor Changes

- 224131f: fixed rawBody parsing in newer programming model v4

## 1.0.2

### Patch Changes

- 228aacc: remove createIssuer eh trigger

## 1.0.1

### Patch Changes

- c8ddeec: upgrade linter to latest version for azure functions and keep current version for backoffice app
- Updated dependencies [c8ddeec]
  - @io-sign/io-sign@1.6.2

## 1.0.0

### Major Changes

- bef709c: Migrating azure programming model from v3 to v4

## 0.21.4

### Patch Changes

- Updated dependencies [4001e1f]
  - @io-sign/io-sign@1.6.1

## 0.21.3

### Patch Changes

- Updated dependencies [eb0f6b6]
  - @io-sign/io-sign@1.6.0

## 0.21.2

### Patch Changes

- Updated dependencies [922073a]
  - @io-sign/io-sign@1.5.0

## 0.21.1

### Patch Changes

- 28df5f5: update copy message in case of rejected signature

## 0.21.0

### Minor Changes

- 491a615: add version info in health check API response

## 0.20.2

### Patch Changes

- 4b06e7c: alignment openapi

## 0.20.1

### Patch Changes

- bcacdc8: migrating the package manager to pnpm and updating GitHub actions
- Updated dependencies [bcacdc8]
  - @io-sign/io-sign@1.4.1

## 0.20.0

### Minor Changes

- efd634a: Upgraded linter and various libraries
  Fixed linting for the new configuration

### Patch Changes

- Updated dependencies [efd634a]
  - @io-sign/io-sign@1.4.0

## 0.19.1

### Patch Changes

- b619a04: Add main in issuer-func package.json

## 0.19.0

### Minor Changes

- 708c5d0: Upgraded Node to version 20

## 0.18.6

### Patch Changes

- 7f33aac: Updated @pagopa/ts-commons and applicationinsights dependencies
- Updated dependencies [7f33aac]
  - @io-sign/io-sign@1.3.5

## 0.18.5

### Patch Changes

- Updated dependencies [47a84f8]
  - @io-sign/io-sign@1.3.4

## 0.18.4

### Patch Changes

- Updated dependencies [a8465c4]
  - @io-sign/io-sign@1.3.3

## 0.18.3

### Patch Changes

- Updated dependencies [d9c3c17]
  - @io-sign/io-sign@1.3.2

## 0.18.2

### Patch Changes

- Updated dependencies [71ea999]
  - @io-sign/io-sign@1.3.1

## 0.18.1

### Patch Changes

- 439b54b: Added environment to SIGNATURE_REJECTED event context

## 0.18.0

### Minor Changes

- 59caea4: Track REJECTED request, code refactor

### Patch Changes

- Updated dependencies [59caea4]
  - @io-sign/io-sign@1.3.0

## 0.17.1

### Patch Changes

- Updated dependencies [bdc1236]
  - @io-sign/io-sign@1.2.0

## 0.17.0

### Minor Changes

- a0cea83: Changed issuer's property from state to status

### Patch Changes

- Updated dependencies [a0cea83]
  - @io-sign/io-sign@1.1.0

## 0.16.5

### Patch Changes

- 2bbef78: Add configuration_id to submitMessageforUserWithFiscalCodeInBody
- Updated dependencies [2bbef78]
  - @io-sign/io-sign@1.0.6

## 0.16.4

### Patch Changes

- Updated dependencies [45c91d2]
  - @io-sign/io-sign@1.0.5

## 0.16.3

### Patch Changes

- b5b03ae: updated ApiKey decoder based on backoffice changes

## 0.16.2

### Patch Changes

- 3e39114: read vatnumber from institution instead of taxcode

## 0.16.1

### Patch Changes

- 2e3e187: updated ApiKey decoder based on backoffice changes

## 0.16.0

### Minor Changes

- a48402e: Updated getIssuerBySubscriptionId to get data from back office instead of database

### Patch Changes

- 7e45f01: Added the time reference into the message sent on send notification's action

## 0.15.0

### Minor Changes

- bd5e2c2: add magic number check on PDF document validation

### Patch Changes

- 60a5170: configure host logging properties to monitor execution on app insight

## 0.14.0

### Minor Changes

- 9e14b34: Added optional input documents_metadata in createSignatureRequest API endpoint

## 0.13.1

### Patch Changes

- Updated dependencies [f154adc]
  - @io-sign/io-sign@1.0.4

## 0.13.0

### Minor Changes

- 3de67e5: Add getRequestsByDossier API endpoint
- 3cdeb38: Added an endpoint to validate pdf document against a given signature field list
- 940c6f1: Fixed the bug that didn't allow documents to be uploaded at the same time

### Patch Changes

- 170169b: (validate-document) make signature fields optional, defaults to empty array
- Updated dependencies [286e6c2]
  - @io-sign/io-sign@1.0.3

## 0.12.0

### Minor Changes

- 0726d13: Add GetRequestsByDossier endpoint

### Patch Changes

- 5a267f0: Added document validation analytics events
- 95d2a1e: Add analytics events
- Updated dependencies [95d2a1e]
- Updated dependencies [95d2a1e]
  - @io-sign/io-sign@1.0.2

## 0.11.1

### Patch Changes

- d4cac27: OpenAPI specification fixes
- Updated dependencies [46dabe7]
  - @io-sign/io-sign@1.0.1

## 0.11.0

### Minor Changes

- c5e2774: Added self-care integration
- ea5efd4: Added `slack` integration
- 76f46cc: Added health-check on the whole infra. [SFEQS-1273]
  `makeFetchWithTimeout` has been moved to the `io-sign` package.
- 7cc0178: Add CreateIssuerByVatNumberView function, triggered by cosmos db to create a lookup table to obtain issuers by their vatNumber
- e6a3334: BREAKING CHANGE: Added `formFields` attribute to `DocumentMetadata` in `io-sign` package
  [SFEQS-1266] Added validation of signature fields and pages during `ValidateUpload` in `io-func-sign-issuer`
  [SFEQS-1216] Fixed infra dependencies
- 5481a80: Require at least one mandatory signature for each dossier
- 43a0284: Added self-care API client
- a0a818d: expand signature request to include issuer e-mail and description
- c5e932d: Add dossier title to Signature Request
- 2e646fd: Added billing event
- 1794895: Add functions to sync Signature Request statuses across the system

### Patch Changes

- 045b0eb: Added third_party_data to notification
- d6e23e4: Fix issuer creation
- e456d1b: - Added headers required by lollipop to `createSignature`
  - Added lollipop infrastructure for API access
  - Added SPID assertion retrieval via lollipop API
  - Implemented forwarding of parameters to QTSP
- 30923e9: Added department field to issuer and created INTERNAL pricing plan
- 0c3c3a7: Change the leaseCollectionName and add leaseCollectionPrefix to CreateIssuerByVatNumber
- 769c7e3: Added support for console log in host.json
- a1fb3ed: Added analytics event implementation for datalake
- 3e00bff: Notification send refactor
  [SFEQS-1323,1329] Fixed sent notification messages
  [SFEQS-1325] Bug fix on updatedAt field
  [SFEQS-1311] Bug fix multiple notifications
- 7469d10: Make "signature_fields" field optional in rest APIs
- 6a3d7b6: fix minor bugs on REST API serialization and error responses
- f5b5f67: Patch signature notification message
- ec71e65: pre-authenticate urls on signed signature requests (issuer)
- 072f30f: Change extensionBundle
- 20d5692: Updated notification message text
- c00d498: Added use of vatNumber instead of taxCode
- d1f4f7e: Set maxPollingInterval for queues to 5 seconds
- fc69f72: Changed notification message
- 8afb588: Moved `getDocument` and `SignatureRequestDraft` to @io-sign package
- 7a0612d: Split analytics and billing event hubs
- Updated dependencies [045b0eb]
- Updated dependencies [8bbb0d6]
- Updated dependencies [c5e2774]
- Updated dependencies [e456d1b]
- Updated dependencies [30923e9]
- Updated dependencies [12100f7]
- Updated dependencies [76f46cc]
- Updated dependencies [a1fb3ed]
- Updated dependencies [7cc0178]
- Updated dependencies [3e00bff]
- Updated dependencies [e9c71c9]
- Updated dependencies [e6a3334]
- Updated dependencies [6a3d7b6]
- Updated dependencies [5481a80]
- Updated dependencies [ea5efd4]
- Updated dependencies [78ae07d]
- Updated dependencies [a0a818d]
- Updated dependencies [ec71e65]
- Updated dependencies [22fee87]
- Updated dependencies [c5e932d]
- Updated dependencies [62f8a61]
- Updated dependencies [8afb588]
- Updated dependencies [8afb588]
- Updated dependencies [c3f6683]
- Updated dependencies [2e646fd]
  - @io-sign/io-sign@1.0.0

## 0.10.0

### Minor Changes

- deb99dd: [SFEQS-1204, SFEQS-1214] Implement `CreateSignatureRequest`, `GetSignatureRequest`, `MarkAsWaitForSignature` Azure Functions

### Patch Changes

- c4952ec: GetSignatureRequest now serialize the correct attributes for each document status [SFEQS-1141]
- Updated dependencies [336cd7a]
- Updated dependencies [deb99dd]
  - @io-sign/io-sign@0.9.0
