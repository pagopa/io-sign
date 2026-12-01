# io-func-sign-events

## 2.5.3

### Patch Changes

- 2667ad2: Remove the application Storage connection string from the Azure app settings
  now that managed identity is in use, and drop the temporary client creation
  logs, preserving local connection-string authentication.

## 2.5.2

### Patch Changes

- 5220129: Support managed identity for application storage while retaining connection
  strings for local development and safe migration.

## 2.5.1

### Patch Changes

- 0fb4ebd: update the Node version to resolve the CVE

## 2.5.0

### Minor Changes

- 71d6005: Implemented deliverWebhookUseCase: send event to the issuer webhook

### Patch Changes

- Updated dependencies [71d6005]
  - @io-sign/hexagonal-azure-functions@1.4.0

## 2.4.0

### Minor Changes

- 9df4003: Add webhook storage queue ingestion trigger

## 2.3.1

### Patch Changes

- d73ea82: Accept ULID and UUID for issuerId

## 2.3.0

### Minor Changes

- 258766c: Add PDND ingestion trigger to io-func-sign-events

### Patch Changes

- Updated dependencies [258766c]
  - @io-sign/hexagonal-azure-functions@1.3.0

## 2.2.1

### Patch Changes

- 71e189a: Bump zod to v4 and typescript to v5
- Updated dependencies [71e189a]
  - @io-sign/hexagonal-azure-functions@1.2.1

## 2.2.0

### Minor Changes

- 9c6a067: Fix esm for azure func

### Patch Changes

- Updated dependencies [9c6a067]
  - @io-sign/hexagonal-azure-functions@1.2.0

## 2.1.0

### Minor Changes

- bc70889: Moving events-func and hexagonal-azure-functions package to ESM

### Patch Changes

- Updated dependencies [bc70889]
  - @io-sign/hexagonal-azure-functions@1.1.0

## 2.0.1

### Patch Changes

- 67e5da8: restore HTTP dependency tracking in Application Insights
- Updated dependencies [67e5da8]
  - @io-sign/hexagonal-azure-functions@1.0.1

## 2.0.0

### Major Changes

- c1536e7: Implementation of hexagonal pattern

### Patch Changes

- Updated dependencies [c1536e7]
  - @io-sign/hexagonal-azure-functions@1.0.0

## 1.0.2

### Patch Changes

- c12ce70: Fix env parsing

## 1.0.1

### Patch Changes

- 8bcd156: Configuring setup of application insights
