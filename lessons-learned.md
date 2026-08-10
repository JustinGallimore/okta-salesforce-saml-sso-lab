# Lessons Learned

## What went well

- Building this in Okta instead of waiting on PingOne AIC tenant access meant I wasn't blocked from getting hands on before shadowing my senior engineer. The core SAML concepts, trust establishment, metadata exchange, identity mapping, transferred directly and gave me a real reference point going into that session instead of a purely theoretical one.
- Using Salesforce's own SAML Assertion Validator and Login History tools instead of guessing from the generic login error was the right call. It narrowed the problem from "something is broken somewhere" to a specific, confirmable status in a couple of steps.
- Treating the Remote Site Settings block and the SAML Enabled toggle as real findings worth documenting, rather than annoyances to skip past, ended up producing a stronger project than a clean first-try success would have.

## What I'd do differently

- I'd check the org level **SAML Enabled** toggle earlier in the build, right after creating the SSO configuration, rather than after building out the full identity mapping and running a live login test. It's a one click setting that's easy to overlook precisely because the SSO configuration page looks complete without it.
- I initially assumed the Salesforce Profile permission "Is Single Sign-On Enabled" from older documentation would be the fix. It cost some time chasing a setting that doesn't exist in the current Enhanced Profile UI. Worth remembering that SAML related Salesforce documentation spans many product versions, and not every historical setting still applies.

## What I'd explore next

- Testing SP initiated login (starting from the Salesforce login page rather than the Okta dashboard) to compare the flow and see whether it surfaces different error detail.
- Adding Just-in-Time (JIT) user provisioning, so new users are created in Salesforce automatically on first SSO login rather than requiring a pre-existing user record with a manually set Federation ID.
- Extending this same lab to cover OIDC as well, since the Okta Integrator Free Plan supports it and it would round out the identity protocol coverage in this portfolio.
