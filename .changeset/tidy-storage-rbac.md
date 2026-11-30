---
"@io-sign/io-sign": patch
"io-func-sign-issuer": patch
"io-func-sign-user": patch
"io-func-sign-events": patch
---

Remove the application Storage connection string from the Azure app settings
now that managed identity is in use, and drop the temporary client creation
logs, preserving local connection-string authentication.
