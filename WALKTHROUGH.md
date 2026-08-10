# Walkthrough: Building SAML SSO Between Okta and Salesforce

> Personal email and IP addresses have been redacted from screenshots below for privacy.

## Prerequisites

- Okta Integrator Free Plan tenant (free, no expiration, non production)
- Salesforce Developer Edition org (free, full admin rights)
- Both accounts registered under a personal email not tied to an employer, since this is a personal lab environment separate from any company infrastructure

## Step 1: Create the Okta tenant

Signed up for Okta's Integrator Free Plan at `developer.okta.com/signup`, not the 30 day Workforce Identity trial. The Integrator Free Plan doesn't expire and supports up to 10 monthly active users, which is more than enough for a personal lab and covers both SAML and OIDC app integrations if I want to extend this later.

![Okta dev tenant created](./screenshots/01_okta_dev_tenant_created.png)
*Okta admin dashboard confirming the Integrator Free Plan tenant is active, 1 of 10 monthly active users in use.*

## Step 2: Scaffold the local project structure

Wrote a small PowerShell script to build out the repo folder structure locally before starting any actual configuration work, so screenshots and documentation would have a home from the very first step.

Hit a Windows execution policy block on the first run, since the script wasn't signed:

![PowerShell execution policy error](./screenshots/02a_powershell_execution_policy_error.png)
*PSSecurityException, script blocked because it isn't digitally signed.*

Resolved it with a scoped bypass for that single execution rather than disabling execution policy system wide:

```powershell
powershell -ExecutionPolicy Bypass -File .\create-okta-salesforce-lab-structure.ps1
```

![PowerShell execution policy fixed](./screenshots/02b_powershell_execution_policy_fixed.png)
*Script running successfully after a scoped, single session execution policy bypass.*

## Step 3: Create the Salesforce Developer Edition org

Signed up for a free Salesforce Developer Edition org, which comes with full admin rights and sample data preloaded.

![Salesforce dev org created](./screenshots/03_salesforce_dev_org_created.png)
*Freshly provisioned Salesforce Developer Edition org, Lightning Experience welcome screen.*

## Step 4: Confirm My Domain

SAML requires Salesforce to have a stable My Domain rather than the default randomly generated org URL. Checked Setup > My Domain and found it was already registered and deployed by default on this newer Developer Edition signup, no manual registration needed.

![Salesforce My Domain confirmed](./screenshots/04_salesforce_my_domain_registration.png)
*My Domain Settings showing the org's domain already deployed and active, a prerequisite for SAML.*

## Step 5: Create the SAML app integration in Okta

In Okta, created a new SAML 2.0 app integration named Salesforce.

![Okta SAML app creation](./screenshots/05_okta_saml_app_creation.png)
*General Settings step of Okta's Create SAML Integration wizard, app named "Salesforce."*

Configured the SAML settings:

- **Single sign on URL:** `https://[my domain].my.salesforce.com`
- **Audience URI (SP Entity ID):** same as above
- **Name ID format:** EmailAddress
- **Application username:** Okta username

![Okta SAML configuration](./screenshots/06_okta_saml_configuration.png)
*Configure SAML step: SSO URL, Audience URI, and Name ID format set to EmailAddress.*

Finished the wizard and landed on the completed app page, which also surfaces the IdP metadata URL needed for the next step.

![Okta SAML app created](./screenshots/07_okta_saml_app_created.png)
*Completed Salesforce app in Okta, Sign On tab showing the IdP metadata URL used in the next step.*

## Step 6: Import Okta metadata into Salesforce

Copied the Okta metadata URL and attempted to import it directly into Salesforce's Single Sign-On Settings using **New from Metadata URL**. This failed on the first attempt:

![Salesforce metadata URL error](./screenshots/08a_salesforce_metadata_url_error.png)
*Salesforce rejecting the metadata URL, Okta's domain isn't yet trusted in Remote Site Settings.*

Root cause and fix documented in [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#issue-1-remote-site-settings-blocking-metadata-fetch).

After adding the Okta domain to Remote Site Settings, the metadata import succeeded and auto populated the Issuer, certificate, and endpoint URLs:

![Salesforce metadata URL fixed](./screenshots/08b_salesforce_metadata_url_fixed.png)
*Metadata imported successfully after adding Okta's domain to Remote Site Settings, Issuer and certificate auto populated.*

## Step 7: Finalize the Salesforce SSO configuration

Renamed the auto generated config from "www" to "Okta" for clarity, and changed **SAML Identity Type** from the default (Salesforce username matching) to **Federation ID**, since Okta is sending Name ID as an email address, not a username.

![Salesforce SSO configuration saved](./screenshots/09_salesforce_sso_configuration_saved.png)
*Finalized SSO config, renamed to "Okta," SAML Identity Type set to Federation ID.*

## Step 8: Map identity and assign the user

Set the **Federation ID** field on my Salesforce user to match the email used as my Okta login, and assigned myself to the Salesforce app in Okta.

![Okta user assignment](./screenshots/10_okta_user_assignment.png)
*User assigned as an individual to the Salesforce app in Okta's Assignments tab.*

## Step 9: Test the login

Logged into the Okta end user dashboard in a private browser window to confirm the login worked independent of any existing Salesforce session.

![Okta end user dashboard](./screenshots/11_okta_end_user_dashboard.png)
*My Apps dashboard showing the assigned Salesforce tile, ready to test the SSO handoff.*

Clicking the Salesforce tile initially failed:

![SSO login error](./screenshots/12a_sso_login_error.png)
*Generic Salesforce SSO error returned on the first live login attempt.*

Full diagnostic path, including a manual SAML assertion validation that passed every check while the live login still failed, is documented in [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#issue-2-saml-enabled-toggle-disabled-at-org-level).

Root cause found and fixed:

![SAML disabled at org level](./screenshots/12d_salesforce_saml_disabled.png)
*Root cause found: the org wide SAML Enabled toggle was unchecked, separate from the SSO provider config itself.*

## Step 10: Successful SSO login

With SAML Enabled turned on at the org level, retried the login from the Okta end user dashboard and landed directly inside Salesforce, fully authenticated, no separate password prompt.

![SSO login success](./screenshots/12e_sso_login_success.png)
*Successful IdP initiated login, landed directly in Salesforce with no separate password prompt.*
