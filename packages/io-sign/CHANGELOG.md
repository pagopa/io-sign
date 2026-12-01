# @io-sign/io-sign

## 1.14.3

### Patch Changes

- 2667ad2: Remove the application Storage connection string from the Azure app settings
  now that managed identity is in use, and drop the temporary client creation
  logs, preserving local connection-string authentication.

## 1.14.2

### Patch Changes

- 5220129: Support managed identity for application storage while retaining connection
  strings for local development and safe migration.

## 1.14.1

### Patch Changes

- 64aa47a: Require only the Cosmos DB credentials for the selected authentication mode,
  allowing Azure connection string settings to be removed while preserving local
  connection-string authentication.

## 1.14.0

### Minor Changes

- a301e5b: IONotificationService now returns NotificationNotAllowedError, mapped to 403 Forbidden, when the citizen doesn't allow messages from the service (previously ActionNotAllowedError, mapped to 400 Bad Request)

## 1.13.3

### Patch Changes

- 8dcacc3: track the messageId of the outcome notification (SIGNED/REJECTED) sent when a signature request is closed

## 1.13.2

### Patch Changes

- 491bcda: add error log in getProfile

## 1.13.1

### Patch Changes

- 25d222e: chore: remove dead analytics/billing env vars

## 1.13.0

### Minor Changes

- 238c349: Clean up from old event hub producer clients

## 1.12.0

### Minor Changes

- ca6a9af: Add sign-events eventhub implementation

## 1.11.7

### Patch Changes

- 3efa723: Add backoffice webhook endpoints

## 1.11.6

### Patch Changes

- 71e189a: Bump zod to v4 and typescript to v5

## 1.11.5

### Patch Changes

- 4fe50c8: fix range on DocumentMetadata title type definition

## 1.11.4

### Patch Changes

- 92fcb86: Fix OpenAPI decode regex AppVersion on io-profile

## 1.11.3

### Patch Changes

- a690703: remove eventhub weu write

## 1.11.2

### Patch Changes

- f94aed0: Fix default message subject trimming to 120 chars

## 1.11.1

### Patch Changes

- 7d06e13: increase timeout external api
- 949644b: increase timeout when calling pdv api

## 1.11.0

### Minor Changes

- 1f70112: Removed and replaced deprecated symbols

## 1.10.0

### Minor Changes

- bcbd02c: send event to Event Hub in ITN and WEU

## 1.9.0

### Minor Changes

- 7b64d31: switch traffic to itn signed documents container with weu fallback

## 1.8.0

### Minor Changes

- fb57d04: add a method to truncate the message subject if it is longer than 121 characters

## 1.7.0

### Minor Changes

- 2593e4c: Switch validated-documents container to ITN with migration-kit

## 1.6.3

### Patch Changes

- 0f28a30: fix app insight init

## 1.6.2

### Patch Changes

- c8ddeec: upgrade linter to latest version for azure functions and keep current version for backoffice app

## 1.6.1

### Patch Changes

- 4001e1f: mapping cosmos db to many error to custom error

## 1.6.0

### Minor Changes

- eb0f6b6: Changes to BufferResponse to support v4 programming model. Added visibilityTimeout on queue sendMessage

## 1.5.0

### Minor Changes

- 922073a: add whitelist ip validation

## 1.4.1

### Patch Changes

- bcacdc8: migrating the package manager to pnpm and updating GitHub actions

## 1.4.0

### Minor Changes

- efd634a: Upgraded linter and various libraries
  Fixed linting for the new configuration

## 1.3.5

### Patch Changes

- 7f33aac: Updated @pagopa/ts-commons and applicationinsights dependencies

## 1.3.4

### Patch Changes

- 47a84f8: Set vatNumber in sc-contracts as nullish

## 1.3.3

### Patch Changes

- a8465c4: Set vatNumber property in sc-contracts as optional

## 1.3.2

### Patch Changes

- d9c3c17: Set vatNumber in sc-contracts as nullish

## 1.3.1

### Patch Changes

- 71ea999: Set vatNumber in sc-contracts as optional field

## 1.3.0

### Minor Changes

- 59caea4: Track REJECTED request, code refactor

## 1.2.0

### Minor Changes

- bdc1236: Removed public API endpoints from backoffice-app

## 1.1.0

### Minor Changes

- a0cea83: Changed issuer's property from state to status

## 1.0.6

### Patch Changes

- 2bbef78: Add configuration_id to submitMessageforUserWithFiscalCodeInBody

## 1.0.5

### Patch Changes

- 45c91d2: submitMessageForUser now sends ADVANCED messages

## 1.0.4

### Patch Changes

- f154adc: Exclude text fields from PDF metadata

## 1.0.3

### Patch Changes

- 286e6c2: Added `signerId` to billing and analytics events.

## 1.0.2

### Patch Changes

- 95d2a1e: Add analytics events
- 95d2a1e: Adds a try-catch to the pdf-lib library to avoid unhandled errors.

## 1.0.1

### Patch Changes

- 46dabe7: Adds a try-catch to the pdf-lib library to avoid unhandled errors.

## 1.0.0

### Major Changes

- e6a3334: BREAKING CHANGE: Added `formFields` attribute to `DocumentMetadata` in `io-sign` package
  [SFEQS-1266] Added validation of signature fields and pages during `ValidateUpload` in `io-func-sign-issuer`
  [SFEQS-1216] Fixed infra dependencies

### Minor Changes

- 8bbb0d6: Add io-func-sign-support service
- c5e2774: Added self-care integration
- 76f46cc: Added health-check on the whole infra. [SFEQS-1273]
  `makeFetchWithTimeout` has been moved to the `io-sign` package.
- a1fb3ed: Added analytics event implementation for datalake
- 7cc0178: Add vatNumber field to issuer
- 5481a80: Require at least one mandatory signature for each dossier
- a0a818d: expand signature request to include issuer e-mail and description
- c5e932d: Add dossier title to Signature Request
- 2e646fd: Added billing event

### Patch Changes

- 045b0eb: Added third_party_data to notification
- e456d1b: - Added headers required by lollipop to `createSignature`
  - Added lollipop infrastructure for API access
  - Added SPID assertion retrieval via lollipop API
  - Implemented forwarding of parameters to QTSP
- 30923e9: Added department field to issuer and created INTERNAL pricing plan
- 12100f7: Added custom SAML mock and implement getFieldValue in PDF infra
- 3e00bff: Notification send refactor
  [SFEQS-1323,1329] Fixed sent notification messages
  [SFEQS-1325] Bug fix on updatedAt field
  [SFEQS-1311] Bug fix multiple notifications
- e9c71c9: Added utility function to log through console
- 6a3d7b6: fix minor bugs on REST API serialization and error responses
- ea5efd4: Add client utils to @io-sign
- 78ae07d: Added support for REJECTED status for signature request. [SFEQS-1277]
  Added a preliminary status check before signature creation
- ec71e65: pre-authenticate urls on signed signature requests (issuer)
- 22fee87: Add WAIT_FOR_QTSP status to signature request
- 62f8a61: Add environment to issuer data model
- 8afb588: Implement endpoints for third party message attachments
- 8afb588: Moved `getDocument` and `SignatureRequestDraft` to @io-sign package
- c3f6683: - Added deleteBlobIfExist in io-sign package
  - Added deletion of previous filledDocument in createFilledDocument

## 0.9.0

### Minor Changes

- deb99dd: [SFEQS-1204, SFEQS-1214] Implement `CreateSignatureRequest`, `GetSignatureRequest`, `MarkAsWaitForSignature` Azure Functions

### Patch Changes

- 336cd7a: document state machine now correctly resets state-specific attributes [SFEQS-1146]
