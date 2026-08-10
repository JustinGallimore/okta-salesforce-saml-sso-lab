# Okta to Salesforce SAML SSO Lab

A hands on lab building a working SAML 2.0 single sign on integration between Okta (Identity Provider) and Salesforce (Service Provider), including a full troubleshooting arc through three real configuration errors encountered along the way.

> **Note:** Personal email addresses and public IP addresses have been redacted from screenshots throughout this repository for privacy. All other configuration values (URLs, Entity IDs, certificates, tenant names) are shown as is since they belong to disposable developer and sandbox environments with no production data.

## Why I built this

I wanted hands on, end to end experience building a SAML SSO integration from scratch, configuring both sides of the trust relationship, mapping identity between systems, and working through real configuration errors rather than following a tutorial that skips the messy parts. Okta and Salesforce make an ideal pairing for this since both offer free, fully featured developer environments with no time limit.

## What this demonstrates

- Configuring a SAML 2.0 Identity Provider from scratch in Okta
- Configuring a SAML 2.0 Service Provider from scratch in Salesforce
- Establishing trust between IdP and SP using IdP metadata
- Mapping identity between systems using Federation ID and Name ID
- Diagnosing and resolving three separate real world configuration errors, not staged ones
- Using Salesforce's built in SAML Assertion Validator and Login History as diagnostic tools
- Documenting a security build the way I'd document one at work, including what went wrong and why

## Tech stack

| Component | Tool |
|---|---|
| Identity Provider | Okta (Integrator Free Plan) |
| Service Provider | Salesforce (Developer Edition) |
| Protocol | SAML 2.0 |
| Identity mapping | Federation ID matched to Email Address Name ID format |
| Scripting | PowerShell (local project scaffolding) |

## Repo structure

```
okta-salesforce-saml-sso-lab/
├── README.md
├── WALKTHROUGH.md
├── ARCHITECTURE.md
├── TROUBLESHOOTING.md
├── lessons-learned.md
├── screenshots/
├── docs/
│   ├── psia-framework.docx
│   ├── project-narrative.docx
│   └── loom-video-script.md
└── linkedin/
    ├── linkedin-post-showcase.md
    ├── linkedin-post-architecture.md
    ├── linkedin-post-troubleshooting.md
    └── linkedin-post-reflection.md
```

## The short version

Trust relationship built cleanly between Okta and Salesforce, but the live SSO login still failed on the first real attempt even though the SAML assertion itself validated perfectly. Turned out the org level **SAML Enabled** toggle in Salesforce was off the whole time, a setting completely separate from the actual SSO configuration. Full diagnostic path is in [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).

## Full walkthrough

See [WALKTHROUGH.md](./WALKTHROUGH.md) for the complete step by step build with screenshots.

## Architecture and trust flow

See [ARCHITECTURE.md](./ARCHITECTURE.md) for a breakdown of how the IdP and SP trust each other and how the login flow moves between them.

## What I'd do differently

See [lessons-learned.md](./lessons-learned.md).

## Author

Justin Gallimore
IAM Security Engineer
[github.com/JustinGallimore](https://github.com/JustinGallimore)
