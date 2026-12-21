# Query Language

BaSyx Go supports the [AAS Query Language defined by IDTA-01002 v3.2](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/query-language.html) for selecting repository resources and Registry descriptors and filtering fragments inside returned objects. This page covers the BaSyx Go extensions and deviations from the standard. Use the component's Swagger UI to check endpoint availability, URL parameters, and general request and response shapes. Use this page for the runtime-specific query grammar and semantics.

## Supported Endpoints

| Component | Endpoint | Returned object | Valid field roots |
| --- | --- | --- | --- |
| AAS Repository | `POST /query/shells` | Asset Administration Shell | `$aas` |
| AAS Environment | `POST /query/shells` | Asset Administration Shell | `$aas`, plus referenced local `$sm` and `$sme` data |
| Submodel Repository and AAS Environment | `POST /query/submodels` | Submodel | `$sm`, `$sme` |
| AAS Registry, Digital Twin Registry, and AAS Environment | `POST /query/shell-descriptors` | AAS Descriptor | `$aasdesc`; embedded Submodel Descriptors use `submodelDescriptors[]` paths |
| Submodel Registry and AAS Environment | `POST /query/submodel-descriptors` | Submodel Descriptor | `$smdesc` |
| Concept Description Repository and AAS Environment | `POST /query/concept-descriptions` | Concept Description | `$cd` |

The standalone AAS Repository rejects `$sm` and `$sme` fields on `/query/shells` with `400 Bad Request`. Only the AAS Environment follows the candidate AAS's model references into locally stored Submodels and Submodel Elements. Registry roots address descriptors, not Repository resources: `$aasdesc` is not interchangeable with `$aas`, and `$smdesc` is not interchangeable with `$sm`.

The Digital Twin Registry exposes the same `/query/shell-descriptors` language as the standalone AAS Registry.

## Query Structure

Every request requires a top-level `$condition`. It determines which parent objects appear in `result`. Optional `$filters` entries control fragments inside those returned objects. A **fragment** is a nested part of a returned resource, such as a field, contained object, or entry in a list. Fragment filters control whether those nested parts are retained in the returned representation. They do not determine whether the parent resource itself appears in `result`.

```json
{
  "$condition": {
    "$eq": [
      { "$field": "$aas#idShort" },
      { "$strVal": "MotorAAS" }
    ]
  }
}
```

Each `$filters` entry requires both `$fragment` and `$condition`. The standard defines only those members. BaSyx Go additionally supports a Boolean `$match` extension for row-local fragment filtering. This flag is distinct from the logical `$match` expression used inside `$condition`:

```json
{
  "$condition": { "$boolean": true },
  "$filters": [
    {
      "$fragment": "$sm#supplementalSemanticIds[]",
      "$match": true,
      "$condition": {
        "$eq": [
          { "$field": "$sm#supplementalSemanticIds[].keys[].value" },
          { "$strVal": "urn:example:semantic:public" }
        ]
      }
    }
  ]
}
```

Unknown members, a missing `$condition`, malformed expressions, unsupported field paths, and roots that are invalid for the endpoint result in `400 Bad Request`.

Omit `$select` to return objects, or use [Identifier Projection](#identifier-projection) to return identifiers. `$filters` serve a different purpose: they conditionally retain or prune supported fragments.

For example, query a local AAS Repository for shells whose `idShort` is `MotorAAS`:

```bash
curl -sS -X POST 'http://localhost:8084/query/shells?limit=1' -H 'Content-Type: application/json' -d '{"$condition":{"$eq":[{"$field":"$aas#idShort"},{"$strVal":"MotorAAS"}]}}'
```

A successful response uses the endpoint's normal paging envelope:

```json
{
  "paging_metadata": {},
  "result": [
    {
      "modelType": "AssetAdministrationShell",
      "id": "urn:example:aas:motor",
      "idShort": "MotorAAS",
      "assetInformation": { "assetKind": "Instance" }
    }
  ]
}
```

## Fields

### Field Roots

The root identifies the model being addressed:

| Root | Refers to |
| --- | --- |
| `$aas` | An Asset Administration Shell |
| `$sm` | A Submodel |
| `$sme` | A Submodel Element |
| `$aasdesc` | An AAS Descriptor, including paths into its embedded Submodel Descriptors |
| `$smdesc` | A Submodel Descriptor |
| `$cd` | A Concept Description |

### Field Paths

A field reference uses `$field` and separates its model selector from its field with `#`. See the specification's [Identification of Fields](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/query-language.html#_identification_of_fields) for the standard notation. Examples:

```text
$aas#assetInformation.globalAssetId
$sm#semanticId.keys[].value
$sme#value
$sme.Metrics.Temperature#value
$aasdesc#submodelDescriptors[].idShort
$smdesc#endpoints[0].protocolinformation.href
$cd#idShort
```

Use dots for nested object members. For supported list paths, `[]` addresses any entry and `[0]`, `[1]`, and so on address one zero-based position. The part between `$sme.` and `#` is the dot-separated `idShort` path of the element and may also contain list selectors. Omitting that path, as in `$sme#value`, searches matching Submodel Elements recursively across the relevant Submodel Element hierarchy. `$sme.Metrics.Temperature#value` targets the explicit path.

Field names and roots are case-sensitive. For descriptor endpoint URLs, the query token is `protocolinformation.href` with a lowercase `i`, even though the regular AAS JSON property is `protocolInformation`. The accepted paths are an explicit subset of the model, so a field that exists in an AAS JSON document is not automatically queryable.

`$sme#valueType` is the declared `valueType` of a Property, for example `xs:int`, also when the Property has no value. `$aasdesc#createdAt` and `$smdesc#createdAt` read as canonical `xs:dateTime` text in UTC with `Z`, such as `2024-01-01T08:00:00Z`, when compared with a string or used with a string operator.

### Values and Types

Values are typed expressions rather than bare JSON scalars:

| Expression | Value |
| --- | --- |
| `{ "$strVal": "Motor" }` | String |
| `{ "$numVal": 48 }` | Number |
| `{ "$boolean": true }` | Boolean; it can also be a complete condition |
| `{ "$dateTimeVal": "2026-01-15T10:30:00Z" }` | Date-time |
| `{ "$timeVal": "10:30:00Z" }` | Time |
| `{ "$hexVal": "16#FF" }` | Uppercase hexadecimal literal |

```{note}
The AAS metamodel uses the XML Schema types `xs:dateTime` and `xs:time`, which also allow values without a time zone; see the [AAS data types](https://industrialdigitaltwin.io/aas-specifications/IDTA-01001/v3.2/spec-metamodel/datatypes.html). `$dateTimeVal` and `$timeVal` accept every literal form of the query language grammar. Seconds, fractional seconds, and the time zone (`Z` or an offset such as `+01:00`) are optional, and date-time literals may omit the `T` separator. For example, `2026-01-15T10:30` and `08:00` are valid. Literals with invalid components, such as `25:00` or an offset beyond 14 hours, are rejected with `400 Bad Request`.
```

The language also provides explicit cast and date-part expressions:

| Expression | Accepted operand |
| --- | --- |
| `$strCast`, `$numCast`, `$boolCast`, `$hexCast` | Any valid value expression |
| `$dateTimeCast` | A string-valued expression, including a field, string literal, or `$strCast` |
| `$timeCast` | A string-valued or date-time expression |
| `$year`, `$month`, `$dayOfMonth`, `$dayOfWeek` | A date-time expression, such as `$dateTimeVal` or `$dateTimeCast` |

For example:

```json
{
  "$lt": [
    { "$numCast": { "$field": "$sme.Temperature#value" } },
    { "$numVal": 48 }
  ]
}
```

Implicit casting of field operands is part of the [standard AAS Query Language](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/query-language.html). BaSyx Go enables it by default with `general.enableImplicitCasts: true`, converting a field operand to the type of the other operand where the conversion is supported. In the example above, `$numCast` can therefore be omitted: comparing the field directly with `$numVal` automatically applies the numeric cast. Explicit casts make the intended interpretation clear and remain useful when `general.enableImplicitCasts` is `false`. A field compared with a date-time, time, number, Boolean, or hex operand is cast to that type even when `general.enableImplicitCasts` is `false`.

The public query language has no null or list literal and no dedicated membership operator.

### Cast and Comparison Semantics

Casts and comparisons follow XSD and XPath semantics and do not depend on the PostgreSQL session time zone.

`$dateTimeCast` and `$timeCast` accept only `xs:dateTime` and `xs:time` text. A date such as `2026-01-15`, a timestamp without `T` or seconds, and other text yield no value, so the comparison does not match. Values without a time zone use UTC. Times compare as instants, so `10:00:00+02:00` equals `08:00:00Z`, and `24:00:00` equals `00:00:00`. Casting a date-time to a time keeps its clock time and time zone. Fractional seconds beyond microseconds are truncated. `$year`, `$month`, `$dayOfMonth`, and `$dayOfWeek` use the value's own time zone, for fields and literals alike: `$year` of `2024-01-01T00:30:00+02:00` is 2024.

`$numCast` and `$boolCast`, including implicit casts, accept only the XPath lexical forms after trimming whitespace. Numbers use decimal or scientific notation, `INF`, `+INF`, `-INF`, or `NaN`. Booleans use `true`, `false`, `1`, or `0`. Other spellings, such as `inf`, `0x10`, `t`, or `yes`, yield no value. `NaN` is neither equal to, less than, nor greater than any number. `$numCast` of a Boolean yields `1` or `0`, and `$boolCast` of a number yields `false` for zero and `NaN` and `true` otherwise. `$numCast` and `$hexCast` of a date-time or time yield no value.

`$strCast` of a number yields the XPath string of an `xs:double`. Magnitudes from 0.000001 up to, but excluding, 1000000 use decimal notation, such as `100` or `0.5`. Other values use scientific notation, such as `1.0E6`. `$strCast` of a date-time or time yields its XPath canonical text and keeps its time zone, for example `2024-01-01T00:30:00.5+02:00`.

Hex values compare as non-negative integers, so `16#0A` equals `16#A`. `$hexCast` of a field trims surrounding whitespace, upper-cases the value, and yields no value unless the result has the form `16#<hex digits>`.

## Conditions and Operators

Every expression object contains exactly one operator.

### Comparison and String Operators

| Operators | Meaning | Operands |
| --- | --- | --- |
| `$eq`, `$ne` | Equal, not equal | Exactly two compatible values; booleans are supported |
| `$gt`, `$ge`, `$lt`, `$le` | Greater than, greater than or equal, less than, less than or equal | Exactly two compatible ordered values |
| `$contains` | Literal substring matching | Exactly two string expressions |
| `$starts-with`, `$ends-with` | Starts or ends with | Exactly two string expressions |
| `$regex` | Matches a regular expression | Exactly two string expressions |

ABAC policies additionally support claim-array membership through `$contains`; see [Claim Array Membership](security.md#claim-array-membership).

String matching is case-sensitive. `$contains`, `$starts-with`, and `$ends-with` compare literally, so `%` and `_` match only themselves. `$gt`, `$ge`, `$lt`, and `$le` order strings by Unicode code point, not by the database collation. Field-to-field comparisons and field-to-field string operations are not supported. Use a field and an appropriately typed literal or cast in normal API queries.

### Logical Operators

| Operator | Shape | Meaning |
| --- | --- | --- |
| `$and` | Array of at least two conditions | All child conditions must hold |
| `$or` | Array of at least two conditions | At least one child condition must hold |
| `$not` | One condition | Negates the child condition |
| `$match` | Array of at least one match expression | All child predicates must hold in one shared list or hierarchy scope |
| `$boolean` | `true` or `false` | Constant condition |

`$not` negates its complete operand, also inside an `$or` whose operands read fields of the same nested data, such as `$sme#idShort`. In a caller query, `$not` over a condition on a nested field, such as a Submodel Element value, holds when no visible entry satisfies the condition, so a candidate whose cast fails is included. ABAC rules evaluate such conditions differently; see [Attribute Evaluation](security.md#attribute-evaluation).

`$match` is not simply another spelling of `$and`. It correlates predicates that address nested data. The separate Boolean `$match` inside a fragment filter has a different purpose, described below.

Direct children of a logical `$match` are limited to comparison expressions, string expressions, or another `$match`. They cannot be arbitrary `$and`, `$or`, `$not`, or `$boolean` expressions.

## Querying Nested Data

### Parent Selection

A condition on a wildcard list path is existential: the parent qualifies when at least one relevant nested entry satisfies that predicate. The parent resource is returned once, not once per matching child. A top-level condition selects parents but does not remove their non-matching nested content.

Predicates inside `$and` have independent nested scopes. They may therefore be satisfied by different list entries or, in an AAS Environment hierarchy query, different referenced Submodels. Use the logical `$match` operator when the predicates must describe the same entry or hierarchy branch.

On the AAS Environment's `POST /query/shells` endpoint, a logical `$match` can combine `$aas`, `$sm`, and `$sme` predicates across related models. The Submodels and their elements need not be embedded in the AAS JSON: BaSyx follows the candidate AAS's model references into locally stored Submodels and their element hierarchies. The `$sm` and `$sme` predicates must hold within the same referenced Submodel. This does not fetch data from remote endpoints. The standalone AAS Repository rejects `$sm` and `$sme` fields on this endpoint.

For example, this AAS Environment query selects shells whose `idShort` is `MotorAAS` and that reference a locally stored `CarbonFootprint` Submodel containing an `AggregatedCarbonFootprint` element with a numeric value below 48:

```json
{
  "$condition": {
    "$match": [
      {
        "$eq": [
          { "$field": "$aas#idShort" },
          { "$strVal": "MotorAAS" }
        ]
      },
      {
        "$eq": [
          { "$field": "$sm#idShort" },
          { "$strVal": "CarbonFootprint" }
        ]
      },
      {
        "$lt": [
          { "$numCast": { "$field": "$sme.AggregatedCarbonFootprint#value" } },
          { "$numVal": 48 }
        ]
      }
    ]
  }
}
```

With `$and` instead, the AAS must still have `idShort` equal to `MotorAAS`, but one referenced Submodel could satisfy the `$sm#idShort` condition while another supplies the matching element.

### Match of Elements in Lists

A logical `$match` whose comparisons read different Submodel Elements under a shared list wildcard holds when one list item satisfies all of them. This condition selects Submodels with a `Batches` item whose `id` is `B-17` and whose `status` is `released` in that same item:

```json
{
  "$condition": {
    "$match": [
      { "$eq": [{ "$field": "$sme.Batches[].id#value" }, { "$strVal": "B-17" }] },
      { "$eq": [{ "$field": "$sme.Batches[].status#value" }, { "$strVal": "released" }] }
    ]
  }
}
```

For nested lists, `A[].B[].x` and `A[].B[].y` must hold in one `B` item, and a condition on `A[].z` must hold on the parent of that item. On the AAS Environment's `POST /query/shells`, the list and the `$sm` conditions must also belong to one referenced Submodel. Before BaSyx Go 1.1.8, a logical `$match` that compared two different named element paths, such as the example above, never matched.

Different element paths in one logical `$match` must share a list wildcard. BaSyx rejects the following with `422 Unprocessable Entity`:

- element paths that share no list wildcard, such as `$sme.A#value` and `$sme.B#value`, or `X[].a` and `Y[].b`, and an unqualified `$sme#value` next to another element path;
- wildcards at the same depth that address different lists, also lists after `#`, such as `A[].x#semanticId.keys[]` and `A[].y#semanticId.keys[]`;
- a fixed index and a wildcard for the same list, such as `Batches[0].id` and `Batches[].status`;
- two different selectors for one list after `#` of the same element, such as `A[].x#semanticId.keys[0].type` and `A[].x#semanticId.keys[1].value`;
- a list wildcard in a field outside `$sme`, such as `$sm#semanticId.keys[].value`, next to an element field with a list wildcard, also one after `#` such as `$sme.Marker#semanticId.keys[].value`.

BaSyx expands two shorthands in every field before these checks. `#semanticId` without `keys` reads as `#semanticId.keys[0]`, a fixed index. `#supplementalSemanticIds` without a selector, bare or followed by `.`, reads as `#supplementalSemanticIds[]`, a list wildcard. For example, `$sme.Parts[].Serial#supplementalSemanticIds.keys[0].value` and `$sme.Parts[].Owner#supplementalSemanticIds.keys[0].value` address two different lists at the same depth and are rejected, and `$sm#supplementalSemanticIds.keys[0].value` counts as a wildcard outside `$sme`.

Two fixed indices in the element path, such as `Lots[].Parts[0]` and `Lots[].Parts[1]`, are allowed and read different parts of the same lot. Use `$and` for independent comparisons, or put the conditions of each list in their own `$match` under `$and`. Such a rewrite can select other resources than the rejected `$match` did in earlier versions.

### Fragment Paths

`$fragment` identifies a part of the returned representation, while `$field` identifies a scalar value used by a condition. The two therefore use different allowed path sets: a valid `$field` path is not automatically a valid `$fragment` path.

For the standard fragment paths, see the `FieldIdentifierFragment` productions in the specification's [Query Grammar](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.2/query-language.html#query-grammar). These examples illustrate the distinction:

| `$field` for a condition | `$fragment` for filtering returned content |
| --- | --- |
| `$sm#semanticId.keys[].value` | `$sm#semanticId.keys[]` selects key entries. |
| `$aasdesc#endpoints[].protocolinformation.href` | `$aasdesc#endpoints[]` selects endpoint objects. |
| `$sme.Metrics.Temperature#value` | `$sme.Metrics.Temperature` selects the complete element. |

BaSyx Go differs from the standard fragment grammar in these ways:

- Filters cannot target mandatory identifiers: `$sm#id` and the `idShort` of a named Submodel Element, such as `$sme.Nameplate.SerialNumber#idShort`, are rejected with `400 Bad Request`. An element `idShort` can be targeted only for SubmodelElementList members, with a path that ends in a list selector, such as `$sme.Items[]#idShort` or `$sme.Items[0]#idShort`. The general `$sme#idShort` fragment likewise applies only to list members.
- Fragments selecting `specificAssetIds`, `submodels`, `submodelDescriptors`, `endpoints`, or reference `keys` require brackets: use `[]` for any entry or a zero-based index such as `[0]` for one position. For example, use `$aas#submodels[]` and `$smdesc#endpoints[]`. The bare forms `$aas#submodels` and `$smdesc#endpoints` are rejected.

The selected root must also be valid for the query endpoint; see [Supported Endpoints](#supported-endpoints).

### Fragment Filters

`$fragment` identifies a supported field, object, or list within the returned parent. Its `$condition` determines whether that fragment remains visible. It does not determine whether the parent is included in `result`.

When the filter's Boolean `$match` is omitted or `false`, its condition is evaluated at parent scope. If any relevant nested entry satisfies the condition, the complete fragment is preserved. For a Submodel with ten `supplementalSemanticIds`, if one has the requested key value, all ten remain in the response.

When the BaSyx-specific `$match` flag is `true`, the condition is evaluated against each current fragment row. Only matching rows remain. With the same ten references, the response retains only those whose own data satisfies the condition. If no row matches, the fragment is empty or omitted as appropriate for that representation, but the parent can still remain in `result` because parent selection is controlled by the top-level `$condition`.

Multiple filters for the same fragment are combined with `AND`. Filters for different fragments are applied independently. Explicit indices restrict filtering to the selected position. Unselected siblings remain unchanged.

Each fragment affects only the model it names. A `$sm` fragment such as `$sm#idShort`, `$sm#semanticId`, or `$sm#supplementalSemanticIds[]` filters the Submodel's own field and leaves the same fields of its Submodel Elements unchanged; use `$sme` fragments for those.

## More Examples

Combine conditions with `$and`:

```json
{
  "$condition": {
    "$and": [
      {
        "$starts-with": [
          { "$field": "$sm#idShort" },
          { "$strVal": "Motor" }
        ]
      },
      {
        "$eq": [
          { "$field": "$sme.Status#value" },
          { "$strVal": "READY" }
        ]
      }
    ]
  }
}
```

Select AAS Descriptors by an embedded Submodel Descriptor field:

```json
{
  "$condition": {
    "$eq": [
      { "$field": "$aasdesc#submodelDescriptors[].idShort" },
      { "$strVal": "Nameplate" }
    ]
  }
}
```

The first request is valid for `/query/submodels`. The second is valid for `/query/shell-descriptors`. A field root valid for one endpoint is not automatically valid for another.

For additional query examples, see the [Query Language Examples](https://github.com/eclipse-basyx/basyx-go-components/blob/v1.1.8/docu/query_language/examples.md) in the BaSyx Go repository.

## Results and Pagination

Successful query responses contain the endpoint's top-level objects in `result` and continuation information in `paging_metadata`. Each matching top-level resource appears once even when several nested entries match. Fragment filters and runtime authorization may remove fields or nested entries from each returned representation.

Query endpoints accept `limit` and `cursor` as URL query parameters. Omit the cursor for the first page, then send the returned opaque cursor with the same request body and `limit` for the next page. See [Pagination](pagination) for the shared response and cursor rules.

The query language provides no caller-controlled sort expression. Results use the endpoint's server-defined cursor order. Clients should not rely on another ordering.

### Identifier Projection

Every query endpoint listed above supports `"$select": "id"`, including the descriptor queries and the corresponding AAS Environment routes:

```json
{
  "$condition": { "$boolean": true },
  "$select": "id"
}
```

The response contains original, unencoded identifiers rather than objects:

```json
{
  "paging_metadata": { "resultType": "Identifier" },
  "result": ["urn:example:submodel:1"]
}
```

The same access rules apply as for object results. Projection does not reveal identifiers of hidden resources. Continue with `paging_metadata.cursor` when present and keep the query body unchanged. All other `$select` values, including arrays, return `400 Bad Request`.

## Limits

BaSyx Go accepts at most 64 JSON container nesting levels and 8192 JSON tokens in a query. Queries that exceed either complexity limit are rejected with `400 Bad Request`.

## Authorization Filters

When runtime authorization supplies an ABAC query filter, BaSyx combines the caller's top-level condition with the authorization condition using `AND`. A caller can narrow the visible result set but cannot broaden it beyond the policy. On a fragment that both the policy and caller filter, both restrictions must hold, so caller filters cannot recover rows hidden by ABAC.

ABAC formulas and filters use the same condition and field syntax, with additional policy-only attribute expressions. ABAC `FILTER` and `FILTERLIST` fragments are subject to the same [fragment target restrictions](#fragment-paths). See [Runtime Security](security) for authorization outcomes and resource filtering.

When a query reads fields of a Submodel or Submodel Element through another resource, such as `$sm` and `$sme` fields in `/query/shells` or `$sme` fields in `/query/submodels`, the ABAC formula of that Submodel is applied once per Submodel. A condition therefore cannot test values that the formula hides from the caller. The access policy, not the request, remains the upper bound on visible parent resources and fragments.

## See Also

- [Pagination](pagination) for cursor handling.
- [Runtime Security](security) for OIDC, ABAC, and authorization filters.
- [Swagger UI and OpenAPI](swagger) for endpoint schemas and availability in the running component.
