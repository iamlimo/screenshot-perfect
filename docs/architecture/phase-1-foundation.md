# Omatek e-Invoice — Proposed Phase 1 Architecture

Status: proposal for review; no application modules, schema, RLS policies, or onboarding flow have been implemented in this discovery step.

## Project-specific decisions

- Keep the existing TanStack Start stack and Lovable Cloud. The uploaded brief's React Router and Edge Function choices do not match this repository's managed runtime; use the existing file-based routes, server functions, and generated Cloud integration instead of a framework migration.
- Keep the browser as a presentation layer. Authenticate users through Lovable Cloud; make signed-in data changes through server functions and database access enforced by row-level security.
- Keep invoice rules and calculations independent of NRS transport. A server-side adapter chooses a clearly labelled mock or a later verified NRS provider. The invoice engine must not call NRS directly.
- Use the Cloud-managed migration workflow for every schema change. Each public table must receive only the needed grants before row-level security and policies are enabled.

## Proposed application layers

```text
Browser (TanStack Start routes and UI)
  ├─ Sign-in / registration / password reset
  ├─ Workspace and business onboarding
  └─ Business screens
       │ authenticated server-function calls
       ▼
Server application services
  ├─ Tenant/business access checks
  ├─ Business and invoice domain services
  ├─ Local validation and NRS schema mapper
  └─ NRS adapter boundary
       ├─ MOCK adapter (offline; marked MOCK)
       ├─ Taxpayer self-integration (only if NRS confirms eligibility)
       └─ SI/APP provider adapter (only after NRS onboarding/approval)
       │
       ├─ Lovable Cloud Auth
       └─ Lovable Cloud PostgreSQL (RLS on every user-facing table)
```

Recommended source placement follows the existing project rather than the uploaded generic React Router tree: page files in `src/routes/`, reusable UI in `src/components/`, domain modules in `src/modules/`, server-function declarations in `src/lib/*.functions.ts`, server-only helpers in `src/lib/*.server.ts`, and provider/domain services in `src/services/`.

## Phase 1 data boundary

No public application tables currently exist in the connected Cloud schema. The following tables are the proposed Phase 1 set; invoice, customer, product, tax, payment, submission, and document tables remain later-phase work.

| Table | Core columns and constraints | Indexes and access purpose |
| --- | --- | --- |
| `tenants` | UUID primary key; display name; created/updated timestamps. A tenant is the access boundary. Create through a controlled function, not an unrestricted client insert. | Primary-key index; member-scoped reads only. |
| `tenant_members` | UUID primary key; `tenant_id` foreign key; `user_id` as a plain UUID; role limited to BUSINESS_OWNER, BUSINESS_ADMIN, ACCOUNTANT, INVOICE_OFFICER, VIEWER; membership status; created timestamp; unique `(tenant_id, user_id)`. Do not add a foreign key to the managed auth-user table. | Index `user_id`, `(tenant_id, status)`, and the unique tenant/user pair for membership checks. |
| `businesses` | UUID primary key; `tenant_id` foreign key; legal and optional trading name; tax/CAC identifiers where provided; contact/address fields; country code default `NG`; currency code default `NGN`; NRS status default `NOT_CONFIGURED`; created/updated timestamps. Keep `(tenant_id, id)` available as a tenant-scoped key for future child tables. | Index `tenant_id`; add a tenant-scoped unique tax-identifier constraint only after identifier/nullability rules are confirmed. |
| `user_roles` | UUID primary key; user ID referencing the managed auth user; platform role limited to SUPER_ADMIN or SUPPORT; granted timestamp; unique `(user_id, role)`. This is separate from business membership roles. | Index `user_id`; authenticated users may read only their own platform-role row; no authenticated direct writes. Platform role never bypasses tenant RLS. |
| `audit_logs` | UUID primary key; `tenant_id` foreign key; actor user ID as plain UUID; action, entity type/ID, non-sensitive metadata, timestamp. Do not store credentials, private keys, or full secret-bearing request headers. | Index `(tenant_id, created_at)` and actor ID; immutable application writes through a controlled server/database function. |

A public `profiles` table is not proposed yet because the onboarding brief does not identify separate user-profile fields. Add it only if the product needs fields such as a user's display name or personal phone number. Branches are also deferred until the first-release multi-location workflow is confirmed.

### Relationship sketch

```text
Managed Auth user
  ├── tenant_members (user_id; plain UUID)
  │      └── tenants
  │            ├── businesses
  │            └── audit_logs
  └── user_roles (platform roles only; protected)

Later phases: businesses ── branches / customers / products / invoices
```

The requested first onboarding flow is assumed to create a tenant, its first BUSINESS_OWNER membership, and its initial business atomically. Whether one tenant may contain multiple businesses remains an owner decision; the proposal supports multiple businesses without sharing access across tenants.

## RLS and database-function proposal

- **No anonymous access:** do not grant `anon` access to these tables.
- **tenants:** authenticated members may read only their own tenant. Creation occurs only through `create_tenant_with_owner()`, which derives the owner from the authenticated request rather than accepting a caller-supplied user ID.
- **tenant_members:** a user may read their own membership; owners/admins may read membership lists within their tenant. Direct client inserts, role changes, and deletes are denied; later invites and role changes go through narrowly scoped, audited functions.
- **businesses:** authenticated members may read businesses in their tenant. In Phase 1, only BUSINESS_OWNER and BUSINESS_ADMIN may create/update business details; all writes must preserve tenant ownership. Other business roles are read-only until their product permissions are defined.
- **user_roles:** authenticated users may read only their own platform-role assignment. No authenticated INSERT/UPDATE/DELETE grant or policy. Platform roles do not imply access to tenant financial data.
- **audit_logs:** tenant-scoped reads for authorised business roles; no direct client INSERT/UPDATE/DELETE. Append through a controlled function.
- **Helper functions:** use tightly scoped, schema-qualified helpers such as `is_tenant_member()` and `has_tenant_role()` to avoid policy recursion; use a fixed safe `search_path`, check the authenticated caller, and grant execution only to the intended roles.
- **Onboarding function:** `create_tenant_with_owner()` should validate the signed-in user and input, create the tenant, owner membership, and initial business in one transaction, and return only the created IDs. It must not accept a user ID or privileged role from the browser.
- **Migration order:** create each table, grant the least required privileges, enable RLS, then create policies in the same migration. Index foreign-key and policy-filter columns. No migration is proposed or applied in this document.

## Phase 1 role separation

Business roles live on `tenant_members`; platform roles live in `user_roles`. BUSINESS_OWNER/ADMIN permissions apply only inside a tenant. SUPER_ADMIN and SUPPORT do not automatically receive any tenant row access. Before any support tooling can inspect customer records, a separate explicit access process with purpose limitation and audit logging must be designed.

## Authentication proposal

Use Lovable Cloud Auth for email registration, email verification, login, password reset, and session handling. Do not enable anonymous sign-ups or automatic email confirmation. The first authenticated user becomes the owner only through the controlled onboarding flow. No social provider is proposed because none was requested.

## Phase 1 verification gates

1. Register two test accounts through the app and create separate tenant/business workspaces.
2. Verify each user can read and update only records in their own tenant; test direct client requests as well as the UI.
3. Verify VIEWER/ACCOUNTANT/INVOICE_OFFICER cannot use owner/admin-only onboarding or membership operations.
4. Verify platform-role rows do not reveal or grant access to tenant business data.
5. Verify creation is atomic: failed onboarding leaves no orphan tenant or membership.
6. Confirm generated migrations are present in version control and the Cloud schema matches the intended RLS/grants.

## Decisions held for review

- Whether a workspace may manage multiple legal entities (the draft supports multiple).
- Whether user-facing personal profile fields are required.
- Whether the first onboarding flow creates one primary business or supports multiple businesses immediately.
- Which NRS integration path Omatek will pursue and which credential/key-protection design is available for tenant-specific credentials.

## Out of scope until approval and access

No authentication UI, business onboarding screens, SQL migration, live NRS adapter, NRS signing/QR code generation, submission queue, invoice module, tax calculation, payment processing, or production status has been built or tested.
