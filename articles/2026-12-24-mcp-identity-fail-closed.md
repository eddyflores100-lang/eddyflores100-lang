# When an AI agent cannot prove its identity: fail closed at the MCP boundary

*24 December 2026 · AliceLabs LLC · Engineering notes*

A useful agent can call tools, update records, and move a workflow forward. But a tool provider needs an answer to a separate question: **what evidence authorizes this request?** A name supplied by the caller is not evidence of identity, and an authentication error is not the same as a temporary service outage.

## A small, testable boundary

In [UTA Shield](https://github.com/eddyflores100-lang/uta-shield), the provider-side HTTP proxy evaluates requests before handing them to the upstream MCP server. Its documented identity mode uses an operator-issued HMAC shared secret. It does not establish a federated public-key identity, and it does not intercept local shell or stdio calls that bypass the proxy.

The following conceptual diagram separates the identity gate, the policy gate, and the upstream call. The *verifier unavailable* branch is a proposed interoperability case, not a currently implemented standalone UTA Shield verdict.

```mermaid
flowchart TD
    A["Agent request"] --> B{"Identity required and verified?"}
    B -->|"No credentials"| C["Reject anonymous request"]
    B -->|"Invalid or unverifiable credentials"| D["Reject authentication"]
    B -->|"Valid credentials"| E{"Tool permitted by policy?"}
    E -->|"No"| F["Reject forbidden tool"]
    E -->|"Yes"| G["Forward to upstream MCP server"]
    G -->|"Response"| H["Evaluate outbound policy"]
    G -->|"Service failure"| I["Return safe upstream error"]
    B -.->|"Proposed: verifier unavailable"| J["Fail closed; separate reason code"]
    C --> K["Audit decision (no raw args/secrets)"]
    D --> K
    F --> K
    H --> K
    I --> K
    J -.-> K
```

## Four reproducible cases

| Input | Expected outcome with required identity | Public evidence |
|---|---|---|
| Valid signed request to a permitted tool | HTTP 200 in the test fixture; `ALLOW_VERIFIED` | [Proxy tests](https://github.com/eddyflores100-lang/uta-shield/blob/main/test/proxy.test.mjs) |
| No credentials | HTTP 401; `REJECT_ANON` | [Identity tests](https://github.com/eddyflores100-lang/uta-shield/blob/main/test/identity.test.mjs) |
| Invalid credentials, unknown agent, or presented credentials without configured keys | `REJECT_AUTH` | [Identity tests](https://github.com/eddyflores100-lang/uta-shield/blob/main/test/identity.test.mjs) |
| Valid identity but disallowed tool under strict ACL | HTTP 403; `REJECT_FORBIDDEN` | [Shield and proxy tests](https://github.com/eddyflores100-lang/uta-shield/blob/main/test/shield.test.mjs) |

The field names above are the actual documented verdicts. Anonymous access is an explicit operator opt-out, not the recommended security posture. Strict allow-list semantics also require the relevant ACL configuration.

## Distinguishing verification failure from service failure

A provider that uses an external verification service should define how its unavailability is handled separately from proof of an invalid signature. The proposed interoperability case is simple: do **not** grant access when identity cannot be established; record a distinct reason such as `VERIFIER_UNAVAILABLE` without exposing credentials.

In the public UTA Shield implementation, verification is local HMAC. An upstream MCP server that cannot be reached or times out has separate, safe HTTP 502/504 handling. These are not evidence that an external identity verifier exists.

This distinction matters because an operator needs to know whether to fix credentials, restore a dependency, or investigate a policy denial. A minimal decision receipt could include policy version, verdict, reason code and a correlation identifier, without raw tool arguments or secrets. This is a design proposal, not a claim that the fields constitute an existing shared standard.

## How to review the evidence

[The public evidence record](https://github.com/eddyflores100-lang/uta-shield/blob/main/EVIDENCE.md) documents 85 passing tests for the v0.2.2 verification run on 23 October 2026. The public CI workflow supports independent reproduction on the documented Node.js versions. Those tests establish the behavior of the tested configuration, not a guarantee of universal protection.

A practical next step is to compare decision receipts across a client-side pre-action control and a provider-side proxy using synthetic cases only, including missing identity, explicit deny and unavailable verification. Keep the failure modes visible; do not quietly turn an ambiguous result into permission.

**Sources:** [UTA Shield README](https://github.com/eddyflores100-lang/uta-shield) · [Evidence and reproduction](https://github.com/eddyflores100-lang/uta-shield/blob/main/EVIDENCE.md) · [Public CI workflow](https://github.com/eddyflores100-lang/uta-shield/blob/main/.github/workflows/tests.yml).

*Prepared with AI assistance for AliceLabs LLC; factual references checked against the public repository. Conceptual illustration authored for this article.*
