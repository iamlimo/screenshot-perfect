# Omatek e-Invoice — NRS Staging Test Plan

Status: plan only. No credentials were provided and no call to NRS staging has been made.

## Preconditions

- Confirm the current API/schema version and eligible integration path with NRS.
- Complete required taxpayer or SI/APP onboarding and approval.
- Obtain the staging base URL, staging API key/secret, BusinessID, taxpayer ID and Service ID as applicable.
- Obtain the official staging public key/certificate, exact signing algorithm and QR test vectors if that path requires them.
- Confirm which staging invoices, payment cases, response codes, and reset procedures NRS authorises.
- Store secrets only in server-side secret storage; do not commit, display, or log them.

## Test sequence

1. **Configuration separation:** prove staging configuration cannot select the production URL or production credentials; confirm secrets are never returned to the browser or written to logs.
2. **Authentication:** make the NRS-approved low-risk health/credential check. Record only pass/fail, timestamp, environment, and request correlation reference—not secret headers.
3. **Local mapping:** map a synthetic internal invoice to the verified NRS UBL JSON/XML format. Test required fields and conditional goods/service classifications with approved fixtures.
4. **IRN:** verify the invoice number, Service ID, date formatting, delimiter, casing, length, and duplicate rules against NRS's official examples. Keep IRN output marked test-only.
5. **Validation:** submit one approved valid fixture and one intentionally invalid fixture to the documented validation operation; compare the complete response with the official expected result.
6. **Signing and QR:** only after NRS confirms the complete algorithm, verify the signing/encryption and QR output against official test vectors; never use real taxpayer keys in development tests.
7. **Submission and lookup:** use only the endpoint and request contract approved for Omatek's path. Verify accepted, rejected, timeout, and duplicate behaviour before enabling retries.
8. **Payment update:** if NRS confirms the operation applies to Omatek's path/version, test unpaid, partial, and paid cases and verify payment status remains independent of invoice validation status.
9. **Failure handling:** after NRS confirms idempotency and retry rules, test bounded retry, timeout recovery, duplicate response protection, and error classification. Do not invent retry semantics.
10. **Audit:** confirm request/response payload versions and hashes are retained for audit with secrets redacted; confirm the entire result is labelled STAGING, not production.

## Release gate

A real NRS staging integration may be called connected only after the approved test sequence passes against the official staging environment and the response evidence is retained. Production remains disabled until separate production credentials, approval, and release checks exist. A mock pass is never evidence of NRS connectivity.
