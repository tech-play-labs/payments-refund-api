# Payment Processing API - Refund Service

## Issues log
| #  | Symptom                  | Cause | Fix | Time lost |
| -- | ------------------------ | ----- | --- | --------- |
| R1 |   all mock endpoints failed                       | /v2 base-path mismatch on the generated Mock environment      |   Use --env-var "baseUrl=.../v2" workaround.  |           |
| R2 |                          |       |     |           |

## Decisions log
| Decision                                 | Alternatives considered                                          | Why                                |
| ---------------------------------------- | ---------------------------------------------------------------- | ---------------------------------- |
| Used the composite onboarding action     | Calling bootstrap and repo-sync separately; the starter workflow |                                    |
| Four environments instead of the default | Two (prod, dev)                                                  | Mirrors the spec's servers         |
| Spec left unchanged for run 1            | Fix F1 and F2 first                                              | Shows the pipeline's real behavior |
| dev is the carrier environment for mock            | /                                              |  the mock is already bound to it. |


## Flagged by AI

### Spec findings: Payments Refund API (v2.1.0)

| ID  | Area       | Finding                                                               | Evidence in spec                                                                                                   | Expected impact                                                                            | Planned handling                                                          | Observed in run | Resolution |
| --- | ---------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- | --------------- | ---------- |
| F1  | Auth       | /health inherits global auth although a health check is normally open | Top-level security lists OAuth2 and JWT; /health has no override payment-refund-api-openapi.yaml                   | Smoke on /health sends auth it shouldn't need                                              | Keep the spec unchanged for run 1; propose security: [] as a follow-up PR |                 |            |
| F2  | Schema     | Example contradicts schema                                            | full_refund example has amount: null; amount is a plain integer with no nullable payment-refund-api-openapi.yaml   | Generated request body or contract validation may fail                                     | Run unchanged first, then fix the example or add nullable: true           |                 |            |
| F3  | Safety     | Create is state-changing with no idempotency key                      | POST /refunds; a duplicate returns 409 payment-refund-api-openapi.yaml                                             | Repeated smoke or monitor runs can issue duplicate refunds, and real ones if aimed at prod | Keep prod read-only; run create only in lower environments                |                 |            |
| F4  | Test data  | Create needs a real captured transaction                              | Rules: captured status, 180-day limit, 5 refunds per transaction payment-refund-api-openapi.yaml                   | Tests can't invent valid data                                                              | Customer to supply a fixture transaction per environment                  |                 |            |
| F5  | Governance | Dangling links                                                        | Examples link to /refunds/{id}/retry and /transactions/{id}, which aren't in paths payment-refund-api-openapi.yaml | These links can't be tested or documented                                                  | Log as a spec-quality gap                                                 |                 |            |
| F6  | Contract   | No 403 documented                                                     | Error code enum has AUTHORIZATION_ERROR; no operation lists 403 payment-refund-api-openapi.yaml                    | Authorization failures aren't part of the contract                                         | Log as a gap; add to the governance rules in the presentation             |                 |            |
| F7  | Auth       | Scopes declared but not applied                                       | OAuth2 defines refunds:read, refunds:write, refunds:admin; operations list none payment-refund-api-openapi.yaml    | Scope-level tests are impossible from the spec                                             | Customer to confirm the scope model                                       |                 |            |
| F8  | Auth       | OAuth2 and JWT naming differ                                          | OAuth2 is authorization code; JWT must carry a plain refunds scope payment-refund-api-openapi.yaml                 | Unclear which token the tests should use                                                   | Ask the customer's identity team                                          |                 |            |
| F9  | Operations | Rate limit                                                            | 100 requests per minute standard; 429 documented payment-refund-api-openapi.yaml                                   | Monitor frequency across four environments could trigger it                                | Set a conservative monitor schedule                                       |                 |            |
| F10 | Infra      | Hosts don't resolve                                                   | All four servers use example.com payment-refund-api-openapi.yaml                                                   | All live smoke and contract calls will fail on DNS                                         | Run against the mock URL to get a green run; document it                  |                 |            |