# A signed agent skill is not permission to act

*25 December 2026 · AliceLabs LLC · Engineering notes*

An agent skill can bundle instructions and executable code. Before an agent loads it, the operator needs to distinguish three different questions: have the bytes changed, who signed them, and what actions may this particular agent perform?

Those questions deserve independent decisions. A valid signature on an instruction to export customer records, for example, is not authorization to export those records.

## Three gates, not one score

A useful reference found in the 24 December public repository sample is [skilllocks](https://github.com/IronWade/skilllocks). Its README describes lockfiles, content-integrity verification, optional Ed25519 publisher signatures, policy auditing and regression evaluations. These are checks for the skill supply chain. The project is licensed under [Apache 2.0](https://github.com/IronWade/skilllocks/blob/main/LICENSE). We inspected the public documentation and license; we have not installed the tool or tested its implementation.

The following design is a proposal for a runtime that loads skills and exposes tools. It is not an existing integration between skilllocks, UTA or MarketNow.

```mermaid
flowchart TD
    A["Pinned skill + expected digest"] --> B{"Bytes match?"}
    B -->|No| X["Reject package"]
    B -->|Yes| C{"Publisher signature valid and trusted?"}
    C -->|No or unknown| Y["Quarantine or review"]
    C -->|Yes| D{"Skill capabilities allowed?"}
    D -->|No| Z["Deny action"]
    D -->|Yes| E{"Current user and tool policy authorize call?"}
    E -->|No| Z
    E -->|Yes| F["Execute bounded tool call"]
    F --> G["Record decision and result"]
    X --> G
    Y --> G
    Z --> G
```

The trust decision should bind the exact revision and digest, not just a repository name. A publisher key must be obtained through a separately trusted channel; a signature under an unfamiliar key does not establish the publisher's identity.

At the action boundary, apply least privilege to the specific tool, user, data and purpose. Reevaluate if any of those change. The records that describe a skill are not themselves executable authority.

## Evidence from a separate AliceLabs exercise

The [Universal Trust Adapter public attribution exercise](https://github.com/alicelabs-llc/universal-trust-adapter#try-uta-a-valid-signature-can-still-cite-the-wrong-source) illustrates why the distinction matters. In six synthetic cases, two independent reviewers, [APS](https://gist.github.com/aeoess/8ee60d80b47949da6e7fe81dd4c1bc02) and [Default Settlement](https://gist.github.com/nutstrut/4dcff65fcb9dc864a610e15d47c29ba8), assessed the evidence. In the wrong-revision case, both verified the signature and artifact digest but found that the cited source contradicted the claim. This is a result about those fixtures, not a general security certification or proof of real code reuse.

At a different boundary, [UTA Shield](https://github.com/eddyflores100-lang/uta-shield#verified-identity-v020-acl-strict-mode-v022) documents operator-issued HMAC authentication and optional strict per-tool ACL enforcement for an MCP HTTP proxy. Authenticated callers can still be denied by policy. It does not establish federated publisher identity or enforce permissions for local processes that bypass the proxy.

## A minimal conformance matrix

| Synthetic condition | Expected runtime decision in the proposed design |
|---|---|
| Modified content, trusted publisher key | Reject: digest mismatch |
| Matching bytes, unknown publisher | Quarantine: trust not established |
| Valid trusted signature, forbidden tool | Deny: policy does not permit action |
| Valid trusted signature, permitted tool, expired authorization | Deny: current authority absent |
| Valid trusted signature and scoped, current authority | Permit only the specified operation |
| Audit or verification unavailable | Fail closed; return a distinct error instead of granting access |

These are proposed acceptance tests, not results from a new implementation. A Rust verifier could represent each decision with separate typed enums for integrity, publisher trust and operation authorization. The runtime can then document what happened without exposing credentials, raw arguments or customer data. It should also preserve enough provenance to reproduce decisions against pinned versions of the package, policy, and test inputs.

For engineering teams, the useful next experiment is small: compare these six cases across independent implementations using synthetic keys, mock tool calls, and an explicit policy. Keep the default operation side-effect-free. A green signature check is evidence of one property; it never replaces a separate authorization decision.

**Sources:** [skilllocks documentation](https://github.com/IronWade/skilllocks) · [UTA independent exercise](https://github.com/alicelabs-llc/universal-trust-adapter) · [UTA Shield documentation](https://github.com/eddyflores100-lang/uta-shield).

*Prepared with AI assistance for AliceLabs LLC; sources checked against public documentation. Diagram and proposed conformance cases are original for this note. No new runtime interoperability or security test is claimed.*
