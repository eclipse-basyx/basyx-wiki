# Operation Invocation and Delegation

This walkthrough invokes the delegated-operation example synchronously and asynchronously. The example adds `5` and `3` and returns an output variable named `sum` with value `8`.

The upstream example uses the [AAS Environment](../aas_environment/index), which exposes the same Submodel Repository operation endpoints and delegation behavior. The standalone Submodel Repository uses the same operation invocation implementation.

```{note}
The [BaSyx Delegated Operations Example](https://github.com/eclipse-basyx/basyx-go-components/tree/v1.1.6/examples/BaSyxDelegatedOperationsExample) contains the Compose stack, delegated service, model fixtures, and requests for synchronous and asynchronous invocation in full-metadata and ValueOnly form.
```

## Modeled Operation Versus Invocation

An AAS `Operation` Submodel Element models input, output, and in-output variables. Storing that element does not install or execute application code. An invocation is executable only when the Operation has an `invocationDelegation` qualifier whose string value is the HTTP or HTTPS endpoint that implements the behavior.

The Repository loads the stored Operation, forwards the request's input and in-output variables to the delegation endpoint, validates the delegated response, and returns an `OperationResult`. Treat the modeled contract, the Repository invocation API, and the delegated implementation as three distinct concerns.

Delegated invocation supports both the normal `OperationRequest` and `OperationResult` representation and the value-only representation. Use `/invoke/$value` for synchronous value-only invocation, `/invoke-async/$value` for asynchronous value-only invocation, and `/operation-results/{handleId}/$value` to retrieve the completed value-only result. Both normal and value-only asynchronous invocation requests require a non-empty `clientTimeoutDuration`. A missing or empty value produces `400 Bad Request`.

## Delegation Prerequisite and Trusted Destinations

The example defines `AddNumbersSync` and `AddNumbersAsync` with qualifiers such as:

```json
{
  "type": "invocationDelegation",
  "valueType": "xs:string",
  "value": "http://delegated-operation-service:8080/delegate/add/sync"
}
```

Set `SMREPO_DELEGATION_TRUSTED_HOSTS` to the delegated endpoint's hostname and port and, for DNS names, every resolved IP address and port that BaSyx may connect to. The example uses:

```text
SMREPO_DELEGATION_TRUSTED_HOSTS=delegated-operation-service:8080,172.28.0.10:8080
```

If the service name, port, or Compose network address changes, update the qualifier and allowlist together.

### Delegated Response Size

Delegated Operation responses are limited by `general.delegatedOperationResponseMaxSizeBytes` or `GENERAL_DELEGATEDOPERATIONRESPONSEMAXSIZEBYTES`. The default is 1 MiB (`1048576` bytes) and applies to synchronous and asynchronous delegation. Increase the limit only when required by the expected result size because delegated responses are buffered in memory.

### Delegated Call Authentication

Delegated call authentication is available from BaSyx Go v1.1.8. Earlier releases ignore the `general.delegation` keys without an error and keep forwarding the caller's `Authorization` header.

`general.delegation.authMode` (`GENERAL_DELEGATION_AUTHMODE`) decides which `Authorization` header the Repository sends to the delegation endpoint. It applies to synchronous and asynchronous invocation, including the `$value` routes. The Submodel Repository, the AAS Repository and the AAS Environment all apply it, because they invoke Operations through the same implementation.

- `forward` sends the caller's `Authorization` header unchanged. An empty `authMode` without any `general.delegation.tokenExchange` setting also means `forward`, so existing deployments keep their behavior.
- `none` sends no `Authorization` header.
- `exchange` exchanges the caller's bearer token for a new access token with OAuth 2.0 Token Exchange ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693.html)) and sends `Bearer <exchanged token>`.

```yaml
general:
  delegation:
    authMode: exchange
    tokenExchange:
      tokenEndpoint: "https://idp.example.com/realms/basyx/protocol/openid-connect/token"
      clientId: "basyx-submodel-repository"
      clientSecretPath: "/run/secrets/token-exchange-client-secret"
      targetAudience: "delegation-target"
      scopes:
        - "operation:invoke"
```

The environment variables are `GENERAL_DELEGATION_TOKENEXCHANGE_TOKENENDPOINT`, `GENERAL_DELEGATION_TOKENEXCHANGE_CLIENTID`, `GENERAL_DELEGATION_TOKENEXCHANGE_CLIENTSECRET`, `GENERAL_DELEGATION_TOKENEXCHANGE_CLIENTSECRETPATH`, `GENERAL_DELEGATION_TOKENEXCHANGE_TARGETAUDIENCE` and `GENERAL_DELEGATION_TOKENEXCHANGE_SCOPES`. Separate several scopes in `GENERAL_DELEGATION_TOKENEXCHANGE_SCOPES` with commas, for example `read,invoke`. Whitespace around an entry is ignored and blank entries are dropped.

Every BaSyx Go service checks these rules at startup, because they share the configuration loader. A service refuses to start in these cases:

- `tokenExchange` settings are present and `authMode` is empty, `forward` or `none`;
- `authMode` has a value other than `forward`, `exchange` or `none`;
- in `exchange` mode, `tokenEndpoint` is not an absolute `https` URL, or it contains user info;
- in `exchange` mode, `clientId` is empty;
- in `exchange` mode, the client secret is empty. When `clientSecretPath` is set, only that file counts: a missing or empty file stops startup even if `clientSecret` is set.

In `exchange` mode, the Repository posts a form to `tokenEndpoint` and authenticates with HTTP Basic authentication using `clientId` and the client secret. Both are form-encoded before Basic encoding, as RFC 6749 section 2.3.1 requires. The form sets the caller's token as `subject_token` and requests an access token (`urn:ietf:params:oauth:token-type:access_token`). `targetAudience` is sent as `audience` and `scopes` as a space-separated `scope`. Both are optional and are left out when empty; `scope` is also left out when no non-blank entry remains. A scope value cannot contain spaces (RFC 6749 section 3.3), so a value with a space is sent as two scopes. The Repository accepts only a `200 OK` response whose `issued_token_type` is an access token and whose `token_type` is `Bearer`. It does not follow redirects from the token endpoint, so the caller's token is never resent to another host. With Keycloak, enable standard token exchange on the client named by `clientId`.

There is no fallback to `forward`. If the caller sends no bearer token, or the exchange fails, the invocation stops before the delegation endpoint is contacted. Synchronous invocation then returns `502 Bad Gateway`. Asynchronous invocation produces a failed `OperationResult`.

The secret file is read again for every exchange, so a rotated secret takes effect without a restart. One trailing LF or CRLF is removed from the file content. Prefer `clientSecretPath` with a mounted secret over an inline `clientSecret`.

The exchange runs within the invocation's `clientTimeoutDuration`, which it shares with the delegated call. A synchronous invocation without `clientTimeoutDuration` uses 30 seconds. Each exchange is also capped at 10 seconds. When the cap ends the exchange, an asynchronous invocation reports `executionState` `Failed`, not `Timeout`.

Error messages returned to the caller contain only the token endpoint's HTTP status and, if present, its OAuth error code, never its response body. Only the standard codes `invalid_request`, `invalid_client`, `invalid_grant`, `unauthorized_client`, `unsupported_grant_type`, `invalid_scope` and `invalid_target` are reported; any other code is dropped.

## Start the Example

Clone the BaSyx Go repository and select the source tag that matches the BaSyx images you intend to run:

```bash
git clone https://github.com/eclipse-basyx/basyx-go-components
cd basyx-go-components
git checkout RELEASE_TAG
cd examples/BaSyxDelegatedOperationsExample
```

Replace `RELEASE_TAG` with the source tag of the latest stable BaSyx Go release. The example's Compose file uses `SNAPSHOT`. Save the following as `compose.release.yml` to use the latest stable images:

```yaml
services:
  aas_environment:
    image: eclipsebasyx/aasenvironment-go:latest
  basyx_configuration:
    image: eclipsebasyx/basyxconfigurationservice-go:latest
```

Start the database, Configuration Service, AAS Environment, delegated service, and data initializer. The AAS Web UI is optional and is not started:

```bash
docker compose -f docker-compose.yml -f compose.release.yml up -d --build \
  db basyx_configuration aas_environment delegated-operation-service data-init
docker compose -f docker-compose.yml -f compose.release.yml logs data-init
docker compose -f docker-compose.yml -f compose.release.yml ps -a data-init
```

Wait for `Delegated operations example data initialized` and an exit code of `0`. The fixture is now available through `http://localhost:8090`. It loads:

- Submodel ID `https://example.com/ids/sm/delegated-operations`;
- encoded path value `aHR0cHM6Ly9leGFtcGxlLmNvbS9pZHMvc20vZGVsZWdhdGVkLW9wZXJhdGlvbnM`;
- Operations `AddNumbersSync` and `AddNumbersAsync`;
- request body `data/invoke-request-add-5-and-3.json`.

When substituting a different Submodel identifier, encode its UTF-8 bytes with Base64URL for the request path. The example uses the unpadded form. BaSyx Go accepts valid padded and unpadded Base64URL values. See [Using the Submodel Repository](usage.md#retrieve-and-replace-the-submodel) for the identifier-encoding guidance. The example directory in the selected checkout contains the Submodel fixture, invocation request, and delegated service used below.

## Synchronous Invocation

Invoke the synchronous fixture through `/invoke`:

```bash
curl --fail-with-body --silent --show-error \
  --request POST \
  'http://localhost:8090/submodels/aHR0cHM6Ly9leGFtcGxlLmNvbS9pZHMvc20vZGVsZWdhdGVkLW9wZXJhdGlvbnM/submodel-elements/AddNumbersSync/invoke' \
  --header 'Content-Type: application/json' \
  --data @data/invoke-request-add-5-and-3.json
```

Expect `200 OK`. The `OperationResult` has `executionState: "Completed"`, `success: true`, and one output argument: the `sum` Property has value `"8"`. This demonstrates `5 + 3 = 8` through synchronous invocation.

## Asynchronous Invocation and Result Retrieval

Submit the same input through `/invoke-async`. Keep automatic redirect following disabled so that the intermediate status and result locations remain visible; in particular, do not add curl's `--location` (`-L`) option.

```bash
curl --include --request POST \
  'http://localhost:8090/submodels/aHR0cHM6Ly9leGFtcGxlLmNvbS9pZHMvc20vZGVsZWdhdGVkLW9wZXJhdGlvbnM/submodel-elements/AddNumbersAsync/invoke-async' \
  --header 'Content-Type: application/json' \
  --data @data/invoke-request-add-5-and-3.json
```

Expect `202 Accepted` with a `Location` header. Copy that returned location rather than constructing a handle URL, resolve it against `http://localhost:8090` if it is relative, and request it without redirect following:

```bash
curl --include 'http://localhost:8090/<returned operation-status path>'
```

While work is pending, status returns `200 OK` with `executionState` `Running`; repeat the same request. When complete, status returns `302 Found` with another `Location` header pointing to the corresponding `/operation-results/` resource. Copy and fetch that returned result location explicitly:

```bash
curl --include 'http://localhost:8090/<returned operation-results path>'
```

Expect `200 OK`. The completed `OperationResult` again has `executionState: "Completed"`, `success: true`, and output `sum` equal to `"8"`.

Asynchronous operation handles are retained for 15 minutes by default. Configure `SMREPO_DELEGATION_ASYNC_TTL` if clients need a different retention period. Retrieve the status and result before the handle expires.

If the Repository's concurrent asynchronous delegation capacity is exhausted, a new asynchronous invocation returns `429 Too Many Requests`. Retry after an active invocation completes.

These are operation-specific resources. Do not apply Registry bulk assumptions about `204` results, consuming a result on retrieval, or bulk retention to delegated-operation results. See [Asynchronous API Operations](../common/asynchronous_requests) for a comparison with other asynchronous BaSyx APIs.

## Failure Diagnosis

If the delegated endpoint returns an error status, synchronous invocation returns `502 Bad Gateway` with an AAS `Result` object (`{"messages":[...]}`). The message identifies the endpoint's status code. Its response body is not exposed. This also applies to `/invoke/$value`.

When an asynchronous invocation fails, both result routes, including `$value`, return `200 OK` with an `OperationResult` whose `success` is `false`. `executionState` is `Timeout` when `clientTimeoutDuration` ran out and `Failed` for every other error. `messages` describe the error, for example `SMREPO-INVOKEOP-DELEGATEDSTATUS delegated operation endpoint returned HTTP 500`. Check `executionState`, not the HTTP status, to detect a failed asynchronous invocation.

| Symptom | Check |
| --- | --- |
| Invocation is not implemented | Confirm the addressed element is an `Operation` and has a non-empty `invocationDelegation` qualifier. A modeled Operation alone is not executable. |
| Target is reported as untrusted | Ensure `SMREPO_DELEGATION_TRUSTED_HOSTS` contains both the qualifier's hostname and port and its resolved IP address and port. Check that the Compose subnet and static service address still match. |
| Delegated call fails or times out | Check the delegated service logs, container network reachability, and qualifier URL. For asynchronous calls, verify the required `clientTimeoutDuration`. For synchronous calls, check it when supplied. The URL is resolved from inside the Repository container, not from the client host. |
| `404` for a status or result | Use the exact returned location and the same caller identity. Verify the handle belongs to the same Submodel identifier and Operation path and has not expired. |
| Status appears to skip the pending state | Fast work can complete before the first poll. A direct `302` to the returned result location is valid; keep redirect following off to observe it. |
| Message contains `SMREPO-TOKEXCH-` | The token exchange failed and the delegation endpoint was not called, so its logs show nothing. Check that the caller sent a bearer token and that the client secret file is readable. Read the HTTP status and OAuth error code in the message. The Repository log has the cause when the secret file cannot be read or the token endpoint cannot be reached. |
| Result reports delegated failure | Read `messages` in the synchronous `502` Result or in the failed asynchronous `OperationResult`, and inspect the delegated service logs for its internal diagnostics. `202 Accepted` confirms submission, not successful execution. |

## API and Shared Asynchronous References

- The running service exposes its exact contract at `/swagger` and `/api-docs/openapi.yaml`.
- [Asynchronous API Operations](../common/asynchronous_requests) compares operation resources with Registry bulk jobs.
