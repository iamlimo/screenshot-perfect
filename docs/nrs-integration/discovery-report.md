# Omatek e-Invoice — NRS Integration Discovery Report

Reviewed: 2026-12-06
Status: documentation review only; no NRS credentials or taxpayer identifiers are available, and no NRS request has been made.

## Executive summary

The official NRS Merchant Buyer Solution documentation provides enough information to design a provider boundary and a local mock, but not enough to claim or implement a complete, tested sandbox submission contract. The first release should use an explicitly labelled mock and keep all NRS credentials and network calls on the server. Do not present an NRS connection, IRN, QR code, validation result, or submission response as real until it has been exercised against the official staging environment.

## 1. Current project inspection

- The repository is a React 19, TypeScript, Vite 8, Tailwind CSS 4 and TanStack Start application. It is not a React Router application; keep the existing file-based routes and managed runtime rather than replacing them.
- Lovable Cloud was connected during this discovery. The generated Cloud authentication middleware is present in `src/start.ts`.
- The only content route is the template placeholder at `/`. There are no Omatek business, invoice, customer, product, or compliance screens yet.
- The current `drizzle/schema.ts` is intentionally blank, the Drizzle migration journal has no entries, and a read-only Cloud schema query returned no public application tables.
- The existing automated test only checks that `/` matches a route. It does not test authentication, tenant isolation, invoice rules, or NRS behaviour.
- The app includes TypeScript, React Query, Zod, the Cloud client packages, and the project's generated database/auth bridge. No product modules are present.

## 2. Official NRS contract findings

### Confirmed in the pages reviewed

| Area | Finding |
| --- | --- |
| Environments | NRS documents separate staging and production environments, with separate endpoint URLs and separate API/secret keys. Staging data is test-only. Exact base URLs were not established in this review and must come from the approved NRS account/onboarding path. [NRS environments](https://einvoice.nrs.gov.ng/docs/environments) |
| Authentication | The reviewed authentication page says registered applications receive an API key and secret key, sent as `x-api-key` and `x-api-secret` headers. These values must remain server-side. [NRS authentication](https://einvoice.nrs.gov.ng/docs/authentication) |
| Provider eligibility | NRS distinguishes System Integrators (SI) and Access Point Providers (APP). The service-provider onboarding page describes a business profile and an NRS service-level agreement; Omatek's approval status is not known and must not be implied. [NRS onboarding](https://einvoice.nrs.gov.ng/docs/introduction/getting-started) |
| API paths and page versions | Examples on the reviewed API pages use `/api/v1/...`. Some documentation pages expose a `version=1.1.6` selector, but that is not enough to assert that the current API contract itself is version 1.1.6. Treat the API release/version as unresolved until NRS confirms it. |
| Invoice format and validation | The SI invoice schema is based on UBL and documents JSON and XML. It documents `POST {base_url}/api/v1/invoice/validate`; fields shown as mandatory include BusinessID, IRN, IssueDate, InvoiceTypeCode, and InvoiceKind. DueDate, IssueTime and PaymentStatus are shown as optional. The complete field-by-field rules must be extracted and reconciled with the approved integration mode before implementation. [NRS invoice schema](https://einvoice.nrs.gov.ng/docs/system-integrator/invoice-schema?version=1.1.6) |
| Goods/services classification | The line schema lists HSNCode and ProductCategory for goods, and ISICCode and ServiceCategory for services. Their applicability and full validation rules should be encoded only after reviewing the complete current schema. [NRS invoice-line schema](https://einvoice.nrs.gov.ng/docs/system-integrator/invoice-schema/invoice-line) |
| IRN ingredients | The SI guide describes composing an IRN from the taxpayer invoice number, NRS-assigned 8-character Service ID, and issue-date stamp in `YYYYMMDD` order. It also says invoice numbers are alphanumeric without special characters. Exact delimiter/case rules and duplicate handling still need confirmation. [NRS IRN guidance](https://einvoice.nrs.gov.ng/docs/system-integrator/generate-irn?version=1.1) |
| Signing and QR | The signing guide describes downloading a crypto file containing a public key and certificate, encrypting a message with the public key, packaging the encrypted data with the certificate, and generating a QR code. The exact algorithm, canonical payload, certificate checks, and test vectors remain unverified from the pages reviewed. [NRS signing/QR guidance](https://einvoice.nrs.gov.ng/docs/system-integrator/qr-code) |
| Invoice exchange | The APP exchange guide documents sender health-check and invoice lookup by IRN/TIN, as well as a transmit-invoice operation. The exact transmit request/response contract and whether this is the correct path for Omatek's chosen SI/APP arrangement must be confirmed before coding. [NRS APP exchange](https://einvoice.nrs.gov.ng/docs/access-point-providers/exchange?version=1.1) |
| Payment updates | An APP page documents a PATCH invoice update with payment status, reference, and amount for partial payment. Its version is shown as 1.2; compatibility with the chosen path and the current contract is unresolved. [NRS invoice update](https://einvoice.nrs.gov.ng/docs/access-point-providers/update?version=1.2) |

### Unverified — do not implement or claim yet

- Current API release/version, exact staging and production base URLs, and whether the same endpoints apply to taxpayer self-integration, SI and APP modes.
- The complete invoice schema, all tax/amount rules, exact JSON/XML serialization, and any NRS-specific tax categories or supported tax rates.
- Exact IRN delimiter/case/length rules, duplicate and idempotency behaviour, and whether IRN generation is entirely local for each supported pathway.
- Signing algorithm/padding, payload canonicalization, certificate-validation rules, QR payload layout, and official test vectors.
- Exact invoice submission operation for Omatek's eligible pathway, complete response/error structures, when an IRN becomes accepted, and status polling rules.
- Webhook/callback support, caller authentication/signatures, retry/backoff rules, rate limits, timeout semantics, and official error-code classification.
- Full payment reporting workflow, including partial payment semantics across the SI and APP pathways.
- Omatek SI/APP onboarding, approval, production-readiness requirements, and the credentials/identifiers that will be issued.

Absence from the pages reviewed is not proof that NRS has no such capability. These items remain UNVERIFIED and require confirmation in the official portal or onboarding process.

## 3. Sandbox access checklist

Before a real staging test, obtain and confirm through the official NRS process:

1. The eligible integration role/pathway for Omatek (taxpayer self-integration, SI, or APP) and its approval/onboarding status.
2. The exact staging base URL and current API/schema version.
3. Staging API key and secret, entered only into server-side secret storage; never paste them into source code or browser settings.
4. A staging-enabled taxpayer's BusinessID, Tax ID where required, and NRS-assigned Service ID.
5. The official staging public key/certificate and the exact signing/QR algorithm instructions and sample vectors, if applicable.
6. NRS-approved test invoices and expected validation, submission, lookup, and payment-update outcomes.
7. Written confirmation of retries, duplicate submission/idempotency, error codes, callback verification, and test-data reset rules.

## 4. Recommended first-milestone boundary

- Establish the Lovable Cloud authentication and tenant/business foundation only after the architecture and onboarding scope are reviewed.
- Define a typed NRS adapter seam and a deterministic mock. Label every mock result `MOCK`; do not store it as a real NRS response or report a live connection.
- Keep invoice calculations independent from the NRS adapter. Do not hardcode tax rates until the applicable NRS and Nigerian tax rules are confirmed.
- Do not implement a real submission, signing, or QR algorithm in this milestone. No production NRS credentials, approval, or sandbox access have been provided.

## Sources

All NRS references above point to the official NRS Merchant Buyer Solution documentation at `einvoice.nrs.gov.ng`. The documentation is the source of truth; this report records only what was visible in the reviewed pages on the date above.
