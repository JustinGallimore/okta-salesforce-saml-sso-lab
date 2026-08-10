# Architecture

## Overview

This lab implements IdP initiated SAML 2.0 single sign on, with Okta acting as the Identity Provider (IdP) and Salesforce acting as the Service Provider (SP).

```
┌─────────────┐                                    ┌──────────────────┐
│             │   1. User logs into Okta           │                  │
│    User     │──────────────────────────────────▶ │   Okta (IdP)     │
│             │                                     │                  │
└─────────────┘                                     └──────────────────┘
       ▲                                                     │
       │                                    2. User clicks Salesforce tile
       │                                       Okta generates signed SAML
       │                                       assertion
       │                                                     │
       │                                                     ▼
       │                                            ┌──────────────────┐
       │        4. Session established              │                  │
       └────────────────────────────────────────────│  Salesforce (SP) │
                3. SP validates assertion against    │                  │
                   configured IdP trust,             └──────────────────┘
                   matches user via Federation ID
```

## Trust relationship

Salesforce trusts Okta because it holds Okta's public signing certificate, obtained during setup by importing Okta's IdP metadata. When Okta sends a signed SAML assertion, Salesforce verifies the signature against that stored certificate. If it matches, Salesforce trusts that the assertion genuinely came from Okta and hasn't been tampered with in transit.

## Identity mapping

Okta sends the authenticated user's identity in the SAML assertion as a **Name ID**, formatted here as an email address. Salesforce receives that Name ID and needs to match it to a real Salesforce user record. This lab uses **Federation ID** matching, meaning Salesforce compares the incoming Name ID against the value stored in each user's Federation ID field, rather than matching against the Salesforce username or a separate Federation ID scheme. This pairing (email format Name ID matched against Federation ID) is a standard, common configuration for this kind of integration.

## Key configuration values

| Value | Purpose |
|---|---|
| Single Sign-On URL (Okta) | Where Okta sends the user after authentication |
| Audience URI / SP Entity ID | Identifies Salesforce as the intended recipient of the assertion, prevents assertion replay against the wrong SP |
| Name ID Format | Tells Salesforce what kind of identifier to expect (email address, in this case) |
| Identity Provider Certificate | Public certificate Salesforce uses to verify Okta's signature |
| Federation ID | The field on the Salesforce user record used to match incoming Name ID values |
| SAML Enabled | Org level master switch controlling whether SAML authentication is permitted at all, separate from having a configured SSO provider |

## Why the trust relationship alone wasn't enough

A subtlety worth calling out: having a fully configured and valid SAML SSO provider in Salesforce does not automatically mean SAML logins are permitted. Salesforce has a separate, org wide **SAML Enabled** setting that gates whether the SAML authentication path is usable at all, independent of whether a specific SSO configuration is correctly built. This lab hit that exact gap, see [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) for the full diagnostic path.
