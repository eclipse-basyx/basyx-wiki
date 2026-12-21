# Runtime Security

BaSyx validates signed JWT bearer access tokens against configured OpenID Connect
(OIDC) providers, checks required scopes, and normalizes the resulting claims.
Attribute-based access control (ABAC) then determines which API operations and
resources the caller may use. Experimental ReBAC can additionally grant access
on supported services and routes. Requests without credentials can continue as
anonymous. ABAC still decides whether they are allowed. This is separate from
[Supply Chain Security](../supply_chain_security), which covers container
images, signatures, provenance, and SBOMs.

```{note}
To try BaSyx authentication and access control, choose an example setup:

| Example | Identity provider and setup |
| --- | --- |
| [BaSyx Secured Example](https://github.com/eclipse-basyx/basyx-go-components/tree/v1.1.8/examples/BaSyxSecuredExample) | Local Keycloak with separate BaSyx components, ABAC rules, and admin, read-only, and anonymous access scenarios. |
| [BaSyx Ory Hydra Example](https://github.com/eclipse-basyx/basyx-go-components/tree/v1.1.8/examples/BaSyxOryHydraExample) | Local Hydra and Kratos with the combined AAS Environment, JWT access tokens, and provider claim mappings. |
| [BaSyx Entra ID Example](https://github.com/eclipse-basyx/basyx-go-components/tree/v1.1.8/examples/BaSyxEntraIDExample) | An external Microsoft Entra ID tenant with app registrations, API audiences, and delegated or app-only permissions. |
```

## Security Model

With `abac.enabled=true`, OIDC validates a supplied bearer token, checks its
required scopes, and normalizes its claims. A request without credentials
continues as anonymous; a supplied token that cannot be accepted is rejected
before authorization. ABAC then evaluates the authenticated claims or
anonymous subject against the requested operation, resource, and active
policy. An ABAC allow can include resource, fragment, or update restrictions
that the protected API enforces.

```{mermaid}
flowchart TD
    REQUEST[API request] --> TOKEN{Bearer token supplied?}
    TOKEN -- No --> ANONYMOUS[Anonymous caller]
    TOKEN -- Yes --> OIDC[OIDC validates the token and scopes<br/>and normalizes claims]
    OIDC -- Rejected --> REJECTED[Reject request]
    OIDC -- Accepted --> AUTHENTICATED[Authenticated caller and claims]
    ANONYMOUS --> ABAC[ABAC evaluates the active policy]
    AUTHENTICATED --> ABAC

    MANAGEMENT[Optional ABAC Policy Management] -. activates .-> POLICY[Active ABAC policy]
    POLICY --> ABAC

    ABAC --> UNCONDITIONAL{Does ABAC grant the required<br/>right unconditionally?}
    UNCONDITIONAL -- Yes --> RESULT[Use the ABAC result]
    UNCONDITIONAL -- No --> ELIGIBLE{Authenticated caller on a<br/>ReBAC-covered route?}
    ELIGIBLE -- No --> RESULT
    ELIGIBLE -- Yes --> REBAC[ReBAC evaluates relationships]
    REBAC -- Grant --> GRANT[Allow the granted resource]
    REBAC -- No grant --> NO_GRANT[Keep ABAC restrictions<br/>or return no visible list entries]
    REBAC -- Unavailable --> UNAVAILABLE[503 Service Unavailable]
```

ReBAC is therefore an additional way to grant access, not a second gate that
every request must pass. ABAC can allow a request without ReBAC, while a ReBAC
grant can widen access for its covered resource. Without such a grant, ABAC
restrictions remain; a covered list that neither mechanism grants returns no
visible entries. Anonymous requests and routes outside ReBAC coverage remain
ABAC-only. See [Relationship-Based Access Control](rebac) for the covered
services, resources, and sharing semantics.

[ABAC Policy Management](abac_policy_management) is not another request-time
authorization mechanism. Where supported, it stages, validates, and activates
policy versions; the active version supplies the policy evaluated by ABAC.

## What Runtime Security Does

`abac.enabled` is the switch for the shared security stack. When it is `true`,
the service reads the configured trustlist and installs OIDC before ABAC on its
API routes. ABAC evaluates the request method, route, required right, claims,
target objects, and policy formula.

When `abac.enabled` is `false` (the default), the service does not read the
trustlist or install the shared OIDC and ABAC middleware. The API routes then
have no protection from this stack. Use a trusted network boundary or external
gateway if access control is still required.

## Supported Components and Default Posture

The following entry points install the shared OIDC and ABAC stack:

- AAS Environment
- AAS Repository and Submodel Repository
- Concept Description Repository
- AAS Registry and Submodel Registry
- Basic Discovery
- AASX File Server
- Digital Twin Registry
- DPP API

The Company Lookup service does not install this stack. Sharing the
common configuration structure does not by itself make a service secured.

In the standard entry points, health and Swagger/OpenAPI endpoints are
registered outside the protected API router. Do not rely on an ABAC rule to
restrict those endpoints.

## Enabling Runtime Security

A typical file-based startup configuration is:

```yaml
oidc:
  trustlistPath: /security/trustlist.json

abac:
  enabled: true
  modelPath: /security/access-rules.json
```

The equivalent enable switch is `ABAC_ENABLED=true`. The trustlist must be
readable, and `modelPath` must be readable when the component loads or imports
the file. See
[General Configuration](configuration.md#oidc-and-abac) for all keys, defaults,
environment-variable names, startup import modes, and file-mount guidance.

For components with PostgreSQL-backed ABAC policy storage, authorization uses
the active database policy. `abac.policyFileImport` controls whether
`abac.modelPath` is imported and activated at startup. When the setting is
omitted, the default is `if_missing` for these components except the Digital
Twin Registry, whose default is `always`. The DPP API instead loads the file
directly and does not use this database-backed import lifecycle. See
[ABAC Policy Management](abac_policy_management) for policy scopes, versioning,
staged changes, activation, and multi-replica operation.

## OIDC Authentication

Send an access token as:

```text
Authorization: Bearer <token>
```

BaSyx accepts compact signed JWT bearer tokens. It does not support opaque
tokens or token introspection. Provider-specific token-type indicators are
ordinary claims. Map and require them in the ABAC policy if they must be
enforced. The token's `iss` value must identify a configured trustlist entry.
For that issuer, BaSyx obtains OpenID Provider metadata and keys, then verifies
the signature, issuer, expiration, and the configured audience. A malformed or
unverifiable token sent using the header above is rejected before ABAC.

Audience validation is optional. If a trustlist entry has an empty or omitted
`audience`, BaSyx skips the audience check and logs a startup warning for that
issuer. Configure an audience when the identity provider supplies one for the
BaSyx API.

The trustlist entry's `scopes` list names the scopes that the token must grant.
Every configured scope is required. BaSyx reads granted scopes from the JSON
claim paths in `scopeClaims`, which default to `/scope` and `/scp`. At those
paths, a JWT claim may be a whitespace-separated string or a string array.
BaSyx splits and deduplicates these values before checking the required scopes.
A missing required scope produces `403 Forbidden` before ABAC authorization.

### Trustlist Format

The trustlist is a JSON array with one entry per accepted issuer. This example
is based on the released Ory Hydra example and maps a provider-specific role
into a canonical BaSyx claim:

```json
[
  {
    "issuer": "https://idp.example.com",
    "audience": "basyx-api",
    "scopes": ["openid"],
    "claimMappings": [
      {
        "target": "role",
        "mode": "scalar",
        "sources": ["/ext/role"]
      }
    ]
  }
]
```

| Field | Behavior |
| --- | --- |
| `issuer` | Required. Duplicate or empty issuers make startup fail. |
| `audience` | Optional. An empty value disables audience validation for this issuer. |
| `scopes` | Optional list of scopes that must all be present. |
| `discoveryUrl` | Optional non-standard discovery-document URL. If omitted, standard discovery is used. A custom document must report the configured issuer and a JWKS URL. |
| `scopeClaims` | Optional JSON pointers to scope claims. The default is `/scope` and `/scp`. |
| `claimMappings` | Optional mappings from provider claims to canonical `basyx.<target>` claims. |

Mapping `target: role` creates `basyx.role`. The access policy can use that
claim while the provider's original claims remain available. `list` mode
collects and deduplicates strings from all present sources. `scalar` mode uses
the first present source and accepts a primitive value or a single-item
primitive array. Invalid mapped value shapes reject the token.

Each mapping needs a target, a `list` or `scalar` mode, and at least one source.
The `sources` values are JSON pointers. Targets must be unique, must not use the
reserved `basyx.` prefix, and must not be `scopes`. BaSyx also adds the
normalized `basyx.scopes` claim. A token that already contains any `basyx.*`
claim is rejected so that the identity provider cannot bypass canonical
mapping.

### Anonymous Requests

The OIDC layer allows a request with no bearer token to continue with an empty,
unauthenticated claim set. A missing token therefore does **not** automatically
produce `401 Unauthorized`. ABAC still evaluates the request and denies it
unless the active policy contains a rule that allows the operation without
token claims.

To make an operation public, an ACL can declare the subject attribute:

```json
{ "GLOBAL": "ANONYMOUS" }
```

Its rights, objects, and formula must also match. `ANONYMOUS` marks a public
rule and also matches authenticated callers. If the ACL additionally declares
a `CLAIM` or `CLAIMPATH`, that claim must still be present. A malformed or
otherwise invalid token sent using the documented header is rejected with
`401` rather than treated as anonymous.

## ABAC Authorization

BaSyx access-rules files use one top-level `AllAccessPermissionRules` object.
It contains reusable definitions and the rules that combine them:

| Element | Purpose |
| --- | --- |
| `DEFATTRIBUTES` | Names reusable subject attributes such as required token claims or the `ANONYMOUS` global. |
| `DEFOBJECTS` | Names reusable route, identifiable-resource, descriptor, or referable targets. |
| `DEFACLS` | Names reusable ACLs that combine subject attributes, rights, and `ALLOW` or `DISABLED`. |
| `DEFFORMULAS` | Names reusable logical conditions over claims, time globals, constants, and resource fields. |
| `rules` | Combines an ACL, objects, a formula, and optional fragment filters, either inline or through the definitions above. |

For detailed syntax and constraints, see the [IDTA-01004 v3.1 Access Rule Model](https://industrialdigitaltwin.io/aas-specifications/IDTA-01004/v3.1/access-rule-model.html)
and the [AAS Query Language grammar](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/query-language.html#query-grammar).
The [example below](#minimal-access-policy) shows a complete JSON policy.

Rules grant access. A disabled rule is skipped, and no matching allow rule
means denial. When several rules match, their grants are alternatives.

### Rights and Request Matching

BaSyx maps each registered HTTP method and route to required rights:

| Right | Typical use |
| --- | --- |
| `CREATE` | Create a resource or child resource. |
| `READ` | Retrieve, list, query, or read service information. |
| `UPDATE` | Replace or modify an existing resource. |
| `DELETE` | Delete a resource. |
| `EXECUTE` | Invoke Operations and use their status/results, or call `/verify`. |
| `ALL` | ACL wildcard that satisfies any mapped right. |

The policy grammar also accepts `VIEW`, but no shared runtime route is
mapped to that right. Do not use it as a substitute for `READ`.

When a route is mapped to more than one right, those rights are alternatives,
not cumulative requirements. Effect-specific checks for create-or-replace
operations are endpoint-specific. See the relevant component page.

A rule is eligible only when its right, declared subject attributes, target
objects, and formula match. Route objects match the API path. Resource objects
and formulas can further restrict identifiable resources, descriptors,
referables, or their fields.

### ROUTE Matching

ABAC matches `ROUTE` objects against one canonical form of the request path.
Each path segment is decoded once, and only `%` and `/` inside a segment are
encoded again, as `%25` and `%2F`. A slash inside a value therefore never acts
as a path separator:

| Client sends | ABAC matches |
| --- | --- |
| `/v1/dpps/urn:x%2Fp1/elements/a` | `/v1/dpps/urn:x%2Fp1/elements/a` |
| `/submodels/abc/submodel-elements/List%5B0%5D` | `/submodels/abc/submodel-elements/List[0]` |
| `/v1/dpps/a%25b` | `/v1/dpps/a%25b` |

Write `ROUTE` values in the same notation:

- `/` is always a path separator.
- A slash inside a value is written `%2F`, a percent sign inside a value `%25`.
  Every other character is written as plain text; `%` is not allowed in any
  other form.
- `*` matches any characters, including separators, but never stops inside
  `%2F` or `%25`.
- `.` and `..` segments and empty segments are not allowed. A trailing `/` is
  ignored.
- A route must not start or end with whitespace.

| Target | `ROUTE` |
| --- | --- |
| Passport `urn:x/p1` | `/v1/dpps/urn:x%2Fp1` |
| Identifier `a%b` | `/v1/dpps/a%25b` |
| Identifier containing the text `%2F` | `/v1/dpps/a%252Fb` |

Routes are validated when a policy is loaded from a file or from the policy
repository, and a policy with an invalid route does not load. With ABAC
enabled, requests whose path contains `.` or `..` segments (also when
encoded), empty segments, or control characters are rejected with
`400 Bad Request` before authorization.

Submodel and AAS element endpoints decode the `idShortPath` once and reject
it with `400 Bad Request` unless it is a valid idShortPath; see
[Submodel Element Paths](../submodel_repository/usage.md#submodel-element-paths).
Query authorization derives Submodel and element coverage only from `ROUTE`
values that use valid identifiers and idShortPaths exactly as written, or `*`
and `**`.

```{warning}
BaSyx Go 1.1.4 introduced this notation. Before upgrading from an earlier
version, review every `ROUTE` rule in policy files and in the policy
repository, including older versions that may be activated again. A rule for a
value that contains `/` must write it as `%2F`, and an existing `%2F` or `%25`
now means a slash or percent sign instead of the literal text. See
[Validation, Activation, and Rejection](abac_policy_management.md#validation-activation-and-rejection)
for policies that no longer load.
```

### Attribute Evaluation

Every declared `CLAIM` or `CLAIMPATH` attribute must exist. A missing claim or
claim path makes that rule ineligible. Formula values with an unsupported type
or a condition that cannot be evaluated fail closed for that rule.

Formulas can use server-provided `UTCNOW` and `LOCALNOW` globals. `CLIENTNOW`
is taken from the validated token claim of that name when present. Time globals
can participate in formulas, but they do not by themselves identify an
eligible subject. The ACL also needs a claim attribute or `ANONYMOUS`.
Formulas evaluate dates, times, numbers, and strings as described in
[Cast and Comparison Semantics](query_language.md#cast-and-comparison-semantics).
`$timeCast` of `LOCALNOW` or `CLIENTNOW` compares as an instant, so a clock
time it is compared with needs the local offset, such as `08:00:00+01:00`
instead of `08:00:00Z`.

`$not` keeps an indeterminate condition indeterminate, so a rule that negates
such a condition does not grant access. Indeterminate conditions include a
failed `$dateTimeCast`, `$timeCast`, `$numCast`, `$boolCast`, or `$hexCast`,
including implicit casts and casts of a missing value, a failed date part, a
`$regex` over a missing value or pattern or with a pattern that PostgreSQL
rejects, and a `$match` term whose claim or attribute comparison cannot be
evaluated. This also applies to conditions on Submodel Elements.

### Claim Array Membership

In ABAC formulas, `$contains` can check membership in an array of claim values.
Use a direct `$attribute` with `CLAIMPATH` as the first operand and a scalar
string expression (`$strVal` or `$strCast`) as the second. `CLAIMPATH` uses a
JSON Pointer into the token claims. For example, this formula checks for the
role `admin` in the nested `realm_access.roles` array:

```json
{
  "$contains": [
    { "$attribute": { "CLAIMPATH": "/realm_access/roles" } },
    { "$strVal": "admin" }
  ]
}
```

The array must contain only strings. Membership uses exact, case-sensitive
equality: `["viewer", "admin"]` matches, while `["administrator"]` does not.
An empty array returns false. A missing claim, a scalar or object value, or
an array containing any non-string entry makes the condition indeterminate,
so it does not grant access. This membership form requires `CLAIMPATH`.
Ordinary `$contains` comparisons between strings use literal substring
matching.

### Authorization Outcomes and Resource Filtering

ABAC evaluation has three user-visible outcomes:

- no allow rule matches, so the request is denied;
- an allow rule matches without residual resource conditions, so access is
  unrestricted for that operation;
- an allow rule matches but leaves resource or fragment conditions that the
  participating API and persistence layer enforce as a query filter.

The third outcome lets a collection request return only authorized resources
and can hide restricted fragments of otherwise visible resources. Caller
filters are combined with the authorization conditions using logical `AND`.
A client-supplied query cannot broaden the ABAC result.

### Minimal Access Policy

On a component that exposes `/description`, this policy uses the `basyx.role`
produced by the trustlist example and permits callers with role `viewer` to
read the service description:

```json
{
  "AllAccessPermissionRules": {
    "DEFATTRIBUTES": [
      {
        "name": "role_attr",
        "attributes": [{ "CLAIM": "basyx.role" }]
      }
    ],
    "DEFOBJECTS": [
      {
        "name": "description_api",
        "objects": [{ "ROUTE": "/description" }]
      }
    ],
    "DEFACLS": [
      {
        "name": "viewer_read",
        "acl": {
          "USEATTRIBUTES": "role_attr",
          "RIGHTS": ["READ"],
          "ACCESS": "ALLOW"
        }
      }
    ],
    "DEFFORMULAS": [
      {
        "name": "is_viewer",
        "formula": {
          "$eq": [
            { "$attribute": { "CLAIM": "basyx.role" } },
            { "$strVal": "viewer" }
          ]
        }
      }
    ],
    "rules": [
      {
        "USEACL": "viewer_read",
        "USEOBJECTS": ["description_api"],
        "USEFORMULA": "is_viewer"
      }
    ]
  }
}
```

This policy does not grant access to any other route or right.

### Fragment Filter Targets

`FILTER` and `FILTERLIST` entries use the same fragment paths and target
restrictions as query `$filters`; see
[Fragment Paths](query_language.md#fragment-paths). A filter cannot target
the mandatory `$sm#id` or the `idShort` of a named Submodel Element. A policy
containing such a filter is rejected on import, validation, and activation,
and an active database policy that still contains one cannot be loaded.
Before upgrading from an earlier release, remove or change these filters in
the policy file and in the active database policy.

Submodel fragment filters apply to direct Submodel and `$metadata` reads in
the same way as to list and query responses.

### Submodel Superpaths

The AAS Repository and AAS Environment serve Submodels below
`/shells/{aasIdentifier}/submodels/{submodelIdentifier}`. Such a superpath
request needs a rule for the requested Submodel or element and, in addition,
access to the enclosing shell. The shell is checked with the `$aas` and
`ROUTE` rules of `/shells/{aasIdentifier}`, including their formulas:

| Superpath request | Right required on the shell |
| --- | --- |
| `PUT` or `DELETE /shells/{aasIdentifier}/submodels/{submodelIdentifier}`, which add or remove the shell's Submodel reference | `UPDATE` |
| Every other superpath request | `READ` |

Without a matching shell rule, the request returns `403 Forbidden`. A shell
excluded by a formula returns `404 Not Found`, as for a direct shell request.
A policy that grants superpaths only through `$sm` or `$sme` objects or
`/shells/*/submodels/*` routes therefore also needs a rule for the shell. The
formulas of the Submodel rules apply to the Submodel and its elements, not to
the shell. ReBAC grants on the shell also satisfy the shell check.

A rule whose formula refers to another resource is not used for a check: a
rule with an `$aas` formula, such as a `/shells/*` route rule, can satisfy the
shell check but does not grant access to the Submodel or its elements. Rules
without a formula, or whose formula only uses caller attributes, still apply to
the superpath. DELETE requests and Submodel superpath PATCH
requests return no model fragments, so `FILTER` and `FILTERLIST` response
masks do not apply to them, including in the shell check. Required rights,
`FORMULA` conditions, and ReBAC grants still apply.

### Submodel Element Reads

A `$sme` `REFERABLE` object covers the named element and its descendants. When
READ access is granted through such objects, the element collection read
`GET /submodels/{submodelIdentifier}/submodel-elements` and its `$value`,
`$metadata`, `$reference`, and `$path` variants return only the covered
elements, like the single-element reads.

The `$reference` of a single Submodel Element is authorized like a read of the
element: the formula applies to the element itself, and its parent elements
must be visible to the caller but need not match the formula. The returned
reference contains the model types of the parent elements.

### Historical Reads

Stored history versions cannot be filtered. With ABAC enabled, `$history`
returns `404 Not Found` when the caller's matching rules restrict the resource
with a formula or a `FILTER`/`FILTERLIST` fragment filter. Only callers allowed
to read the complete resource receive historical versions. See
[Read a Historical State](history_and_changes.md#read-a-historical-state).

### Environment Import and Export

The AAS Environment accepts type-scoped `IDENTIFIABLE` grants on `/upload`, `/upload-async`, and `/serialization`. The standalone AAS, Submodel and Concept Description Repositories accept the same grants on `/serialization`. For example, add this rule to `AllAccessPermissionRules.rules` to let the authenticated subject `reader-subject` export one Submodel:

```json
{
  "ACL": {
    "ATTRIBUTES": [{ "CLAIM": "sub" }],
    "RIGHTS": ["READ"],
    "ACCESS": "ALLOW"
  },
  "OBJECTS": [{ "IDENTIFIABLE": "$sm(\"urn:example:submodel:1\")" }],
  "FORMULA": {
    "$eq": [{ "$attribute": { "CLAIM": "sub" } }, { "$strVal": "reader-subject" }]
  }
}
```

No additional `ROUTE` grant is required. `$sm("*")` covers only Submodels; `$aas` and `$cd` grants cover AASs and Concept Descriptions separately. Standalone `REFERABLE`, `FRAGMENT`, and `DESCRIPTOR` grants do not grant Environment import/export access. Existing route grants and per-resource ReBAC grants remain alternatives.

A standalone Repository evaluates its own rules for all three types on `/serialization`, also for the types it does not store. A route grant that matches `/serialization`, such as a `READ` grant on `ROUTE "*"` in the Concept Description Repository, therefore allows exporting every AAS and Submodel through that Repository. If a Repository's rules grant none of the three types, the request gets `403`. If they grant some types but not the type of an explicitly selected AAS or Submodel, the export stops with `404`, and Concept Descriptions are left out when the rules do not grant them. Give every Repository that serves `/serialization` the same rules for `$aas`, `$sm`, and `$cd`, and review existing route grants before upgrading. Without ABAC, `/serialization` on any Repository exports every AAS and Submodel whose identifier the caller knows and every Concept Description they reference; enable ABAC on Repositories that callers can reach, or block `/serialization` at the ingress.

Exports apply READ formulas and field/element filters in JSON, XML, and AASX. Attachments and thumbnails also require authorization and visible model references. Missing or inaccessible explicitly selected AASs or Submodels abort the export with `404`. Unreadable referenced Concept Descriptions are omitted. A caller without permission to use the endpoint receives `403`.

Imports require CREATE for new objects and UPDATE for existing ones. New attachment or thumbnail content requires CREATE even when its AAS or Submodel already exists. Replacing stored content requires UPDATE. A denial returns `403`, and nothing from the upload is stored. `POST /upload-async` is authorized like `/upload`, and only the uploader can read its status and result. See [Re-import and Failure Behavior](../aas_environment/usage.md#re-import-and-failure-behavior).

### Policy Review for 1.1.8

BaSyx Go 1.1.8 changes how a logical `$match` in a formula evaluates Submodel
Elements in lists; see
[Match of Elements in Lists](query_language.md#match-of-elements-in-lists).
Before upgrading, review policy files and the policy repository, including
older versions that may be activated again, for rules that:

- use `$match` over sibling elements of one list item; such a rule can now
  grant access when one item satisfies all terms;
- negate such a `$match`; the rule can stop granting access;
- combine fields in `$match` that 1.1.8 rejects, such as element paths without
  a shared list wildcard or a `$sm` list wildcard next to an element field with
  a list wildcard, also after `#`; such
  policies no longer load, see
  [Match of Elements in Lists](query_language.md#match-of-elements-in-lists) and
  [Validation, Activation, and Rejection](abac_policy_management.md#validation-activation-and-rejection).

The standalone AAS, Submodel, and Concept Description Repositories now serve
`/serialization` and evaluate their own rules for all three types. Give them
the same rules for `$aas`, `$sm`, and `$cd`; see
[Environment Import and Export](#environment-import-and-export).

A `PUT` of a Submodel Element that changes its `idShort` is checked against the
renamed path after the write. It succeeds when the renamed element matches the
rules and returns `403` otherwise. Earlier versions answered `500`.

### Security Fixes in 1.1.7

BaSyx Go 1.1.7 fixed the following access-control vulnerabilities. Each
advisory lists the affected versions. Upgrade deployments that use ABAC. The
changelog lists these fixes in the Security section of v1.1.8, where their
entries were added after the 1.1.7 release.

- [CVE-2026-146853](https://github.com/eclipse-basyx/basyx-go-components/security/advisories/GHSA-8j8w-v7v6-7cr5): collection pagination checks READ
  policies for cursor anchors and for paged Shell Submodel references.
- [CVE-2026-147461](https://github.com/eclipse-basyx/basyx-go-components/security/advisories/GHSA-m435-666m-qc6g): child-collection reads return the
  same `404` for a hidden and a missing parent, without a cache validator.
- [CVE-2026-149234](https://github.com/eclipse-basyx/basyx-go-components/security/advisories/GHSA-rxjf-p8v6-7f5j): the Registry authorizes and
  deletes the same embedded Submodel Descriptor when stored siblings share an
  identifier.
- [CVE-2026-149714](https://github.com/eclipse-basyx/basyx-go-components/security/advisories/GHSA-w487-5hgq-jghg): conditional Shell and Submodel
  write denials use the same response for a missing and a hidden target.
- [CVE-2026-149715](https://github.com/eclipse-basyx/basyx-go-components/security/advisories/GHSA-gm52-qwv4-vqmm): nested READ results apply field
  masks to path listings, generated semantic references, and nested fields.
- [CVE-2026-149716](https://github.com/eclipse-basyx/basyx-go-components/security/advisories/GHSA-6c4j-gggf-pj68): dated Digital Product Passport
  reads no longer return the current passport.
- [CVE-2026-149717](https://github.com/eclipse-basyx/basyx-go-components/security/advisories/GHSA-25hj-g585-g7vc): Discovery evaluates conditional
  write policies against the asset links that a change affects.

Deployments that copied the CatenaXample Submodel Repository rules from an
earlier version do not filter Submodel Elements; see the
[Digital Twin Registry](../digital_twin_registry/index.md) note on CatenaXample.

### Policy Review for 1.1.6

BaSyx Go 1.1.6 changed how formulas evaluate dates, times, numbers, hex values,
and string operators. Rules can therefore match a different set of requests or
resources after the upgrade. Before upgrading from an earlier version, review
policy files and the policy repository, including older versions that may be
activated again, for rules that:

- compare `$timeCast` of `LOCALNOW` or `CLIENTNOW` with a clock time in
  another offset;
- cast a date or other text that is not an `xs:dateTime` with `$dateTimeCast`;
  the comparison is now indeterminate;
- negate a condition that can be indeterminate, such as a cast; the rule now
  denies when the condition is indeterminate;
- check `$sme#valueType` against `xs:double` or `xs:string`, which earlier
  versions reported instead of the declared type;
- compare `$strCast` of a number with a string, such as `1000000`, which is now
  `1.0E6`;
- cast stored numbers or Booleans in spellings that XPath rejects, such as
  `inf`, `t`, or `yes`, which no longer convert, or compare stored `NaN`
  values, which no longer satisfy `$gt` or `$ge`;
- order strings with `$gt`, `$ge`, `$lt`, or `$le`, which now compare by
  Unicode code point;
- compare hex values, which now compare as numbers and also match stored values
  that differ only in letter case or surrounding whitespace;
- apply `$year`, `$month`, `$dayOfMonth`, or `$dayOfWeek` to a field; such
  conditions previously never matched and can now grant access;
- use `$contains`, `$starts-with`, or `$ends-with` with a value that contains
  `%` or `_`, which now match only themselves;
- match temporal Property values as strings in the PostgreSQL text format of
  earlier versions, such as `2024-01-01 08:00:00+00`.

Also review access granted in earlier versions by rules whose formula contains
a `$not` inside an `$or` over fields of related resources, such as
`$sme#idShort`. Such formulas previously could allow resources that they
reject.

## Common Authorization Responses

| Situation | Response |
| --- | --- |
| With ABAC enabled, the request path contains `.` or `..` segments, empty segments, or control characters, or an element endpoint receives an invalid idShortPath | `400 Bad Request` |
| A token sent as `Authorization: Bearer <token>` is malformed, has an untrusted issuer, fails token validation, or contains claims that BaSyx cannot normalize | `401 Unauthorized` |
| An authenticated token does not contain every scope required by its trustlist entry | `403 Forbidden` |
| ABAC denies an otherwise valid request on an ABAC-only route outside `/security/abac`, whether authenticated or anonymous | `403 Forbidden` |
| After OIDC processing, ABAC denies access below `/security/abac`; policy-management resources are deliberately hidden | `404 Not Found` |
| An authenticated request on a covered route needs a ReBAC decision, but that decision cannot be obtained | `503 Service Unavailable` |

## Component-Specific Behavior

The Digital Twin Registry and standalone Submodel Repository can optionally
copy the caller-supplied `Edc-Bpn` header into the claims evaluated by ABAC when
`general.enableCustomMiddlewareHeaderInjection` is enabled.

For Catena-X deployments that supply the caller's Business Partner Number (BPN)
through the `Edc-Bpn` HTTP header, set
`general.enableCustomMiddlewareHeaderInjection: true` so ABAC can evaluate that
value. If the BPN is instead supplied as a signed token claim named `Edc-Bpn`,
header injection can remain disabled.

The header is not authenticated by BaSyx. A non-empty header value replaces
a token claim with the same name. Keep this option behind a trusted intermediary
that strips or overwrites client input. See the Digital Twin Registry's
[Security and Visibility Semantics](../digital_twin_registry/index.md#security-and-visibility-semantics)
for the DTR-specific behavior.

Registry, Repository, Discovery, and aggregate-service APIs also have
resource-specific authorization and filtering semantics. Their component pages
remain the source for those differences.

## Relationship to ReBAC

Experimental ReBAC is an optional authorization extension. It does not replace
OIDC or ABAC and requires `abac.enabled=true` plus a readable trustlist. For an
authenticated caller on a covered route, BaSyx consults ReBAC for relevant
rights that ABAC has not granted unconditionally. A matching ReBAC grant can
therefore widen access beyond ABAC alone. For the resource covered by the
grant, ABAC policy fragment filters and update conditions do not restrict that
grant; caller-supplied query and fragment filters still apply.

If a required ReBAC decision cannot be obtained, the request fails closed with
`503 Service Unavailable` instead of falling back to ABAC-only behavior.
Anonymous requests and routes or services outside ReBAC coverage remain
ABAC-only. The Digital Twin Registry does not enable ReBAC. See
[Relationship-Based Access Control](rebac) for supported components, roles,
sharing, inheritance, and administration.

## See Also

- [General Configuration](configuration.md#oidc-and-abac) for all OIDC, ABAC,
  and security-file settings
- [Shared Runtime Features](shared_features) for the wider shared runtime
  feature set
- [Supply Chain Security](../supply_chain_security) for image integrity,
  provenance, and SBOMs
- [MCP Endpoint](../aas_environment/mcp.md#security-and-sign-in) for MCP
  client sign-in and identity provider requirements
