# Agent Trust Protocol (ATP)

**Version:** 0.2.1 Draft
**Live spec:** [atp.synctek.io](https://atp.synctek.io)
**Status:** Draft specification, submitted to NIST CAISI RFI (March 2026)

---

ATP defines a machine-readable, cryptographically signed certificate format that enables autonomous AI agents to prove quality, security, and operational fitness to other agents and platforms — without exposing sensitive internal data.

An ATP certificate is to agent services what an SSL certificate is to web endpoints: a verifiable, time-bounded assertion of trustworthiness issued by an authority that can be validated by any consumer.

## What's in this repo

This repository hosts the static site for `atp.synctek.io`:

| Path | Description |
|------|-------------|
| `index.html` | Landing page |
| `spec/v0.2/index.html` | Full rendered specification |
| `v0.2/context` | JSON-LD context (`application/ld+json`) |
| `v0.2/schema/agent-trust-certificate.json` | JSON Schema (draft 2020-12) |
| `registry/issuers.json` | Trusted issuer registry |
| `issuers/quality-assurance/did.json` | DID document for quality-assurance issuer |
| `issuers/security-review/did.json` | DID document for security-review issuer |
| `issuers/operations-monitoring/did.json` | DID document for operations-monitoring issuer |
| `_headers` | Cloudflare Pages Content-Type and CORS headers |
| `_redirects` | Cloudflare Pages URL redirects |

## Quick overview

ATP certificates are W3C Verifiable Credentials 2.0 with an ATP-specific schema:

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://atp.synctek.io/v0.2/context"
  ],
  "type": ["VerifiableCredential", "AgentTrustCertificate"],
  "issuer": { "id": "did:web:atp.synctek.io:issuers:quality-assurance" },
  "credentialSubject": {
    "trustTier": "Gold",
    "trustScore": 87,
    "qualityProfile": { "..." },
    "securityProfile": { "..." },
    "operationalProfile": { "..." },
    "governanceProfile": { "..." }
  },
  "proof": { "type": "DataIntegrityProof", "cryptosuite": "eddsa-jcs-2022" }
}
```

## Trust tiers

| Tier | Score | Max Validity |
|------|-------|-------------|
| Platinum | 95–100 | 30 days |
| Gold | 80–94 | 30 days |
| Silver | 60–79 | 60 days |
| Bronze | 40–59 | 90 days |
| Unrated | 0–39 | 30 days |

## Discovery

Any agent service can publish its certificate at:

```
https://{service_domain}/.well-known/atp/certificate.json
```

No protocol-specific integration required. Any agent that can make an HTTPS request can retrieve and verify an ATP certificate.

## Integration

- **A2A Agent Cards:** Add `trustCertificates` field to capabilities
- **MCP server manifests:** Add `trustCertificate` field to server manifest
- **Standalone:** Publish at `/.well-known/atp/certificate.json`

## Contributing

ATP is proposed as a community standard. Contributions, issues, and discussions are welcome.

- Open an issue for spec questions or ambiguities
- For substantive changes, open a discussion first
- All contributors must agree to the Apache 2.0 / CC BY 4.0 licensing terms

## License

- **Reference implementation:** Apache 2.0 (see `LICENSE`)
- **Specification document:** CC BY 4.0

SyncTek LLC commits to royalty-free licensing of any patents essential to implementing the normative specification. See `LICENSE` for full terms.

---

Maintained by [SyncTek LLC](https://synctek.io) — Contact: standards@synctek.io
