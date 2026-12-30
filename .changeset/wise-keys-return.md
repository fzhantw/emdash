---
"@emdash-cms/auth": patch
---

Fixes sign-in for ES256 passkeys that registered successfully but always failed with `invalid_signature`. About 1 in 256 passkeys had their public key stored incorrectly; they now work without being registered again, including when the passkey is the account's only sign-in method. No database changes are needed.
