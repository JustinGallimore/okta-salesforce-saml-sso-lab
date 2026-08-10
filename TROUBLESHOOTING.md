# Troubleshooting

Three real errors were hit during this build, in the order encountered. None were staged, each reflects an actual gap in the configuration that had to be diagnosed and resolved.

> Source IP and username have been redacted from the screenshot in Issue 2 for privacy.

## Issue 1: Remote Site Settings blocking metadata fetch

**Symptom**

Attempting to import Okta's IdP metadata directly via URL in Salesforce's Single Sign-On Settings failed with:

> Error: Invalid Data.
> Specify a public URL from Remote Site Settings.

**Root cause**

Salesforce maintains an allow list of external domains it's permitted to reach out to, called Remote Site Settings. By default, Salesforce blocks outbound calls to any domain not explicitly trusted, even a legitimate metadata URL from a configured IdP. This is a deliberate security control, it prevents a Salesforce org from silently calling out to an untrusted or attacker controlled URL through a misconfigured or malicious integration.

**Fix**

1. Setup > Remote Site Settings > New Remote Site
2. Added the base Okta domain (e.g. `https://integrator-5899534.okta.com`) as an active remote site
3. Retried the metadata import, which succeeded and auto populated the Issuer, certificate, and SSO URLs

**Why this matters**

This is a good example of a security control doing exactly its job. The fix isn't to disable the protection, it's to explicitly and narrowly trust the one domain that actually needs it.

---

## Issue 2: Live SSO login failed despite a fully valid SAML assertion

**Symptom**

Clicking the Salesforce tile from the Okta end user dashboard returned:

> Single Sign-On Error
> We can't log you in because of an issue with single sign-on. Contact your Salesforce admin for help.

**Diagnostic path**

Salesforce intentionally gives end users a vague SSO error for security reasons, so the actual diagnosis required using Salesforce's own tooling rather than guessing from the error text alone.

1. **SAML Assertion Validator** — generated a live sample SAML assertion from Okta and manually validated it against the Salesforce SSO configuration. Every check passed: signature valid, audience matched, subject confirmation valid, timestamps valid. This confirmed the trust relationship itself, certificate, Entity ID, endpoints, was correctly built.

2. **Login History** — since the assertion validated cleanly but the live login still failed, checked Salesforce's Login History for the actual failed attempt, which returned a specific status:

   > Failed: Configuration Error/Perm Disabled

   Per Salesforce's own documentation, this status is intentionally generic and simply indicates something is wrong with the SAML configuration, without specifying what.

3. Ruled out two likely causes before finding the actual one:
   - Checked **My Domain > Authentication Configuration** — not the issue, this setting controls login page display options, not SAML enablement.
   - Checked the assigned **Profile** for an "Is Single Sign-On Enabled" permission — this permission doesn't exist in the current Salesforce Enhanced Profile UI, a dead end from older documentation.
   - Re-verified the **Federation ID** field for an exact match, retyped it fresh to rule out hidden whitespace or casing issues — already correct, not the issue.

4. Found the actual root cause on **Setup > Single Sign-On Settings**: a checkbox labeled **SAML Enabled**, sitting above the SSO provider configuration table, was unchecked.

![SAML disabled at org level](./screenshots/12d_salesforce_saml_disabled.png)

**Root cause**

SAML Enabled is a separate, org wide master switch controlling whether the SAML authentication method is permitted at all. It's entirely independent of having a valid, fully configured SSO provider. The trust relationship, certificate, and identity mapping were all correct the entire time, but the org itself wasn't allowed to use SAML as an authentication method until this box was checked.

**Fix**

Setup > Single Sign-On Settings > Edit > checked **SAML Enabled** > Save.

Retried the login from the Okta end user dashboard, which succeeded on the first attempt afterward.

**Why this matters**

This was the most valuable troubleshooting moment in the whole build. A perfectly valid SAML assertion, confirmed by Salesforce's own validator tool, still failed at login because of an unrelated org level toggle. It's a reminder that SAML trust has multiple independent layers of permission stacked on top of each other, cryptographic trust, identity mapping, and org level policy are all separate gates, and a failure at any one of them can look identical from the outside.
