# Test VORTID Identity Platform 1.1.0-beta.3

Use an isolated test environment. Test actions can change accounts, send messages and create external records. Use only disposable users and systems you control.

## Start with the beta 3 changes

1. With an administrator account, open People, Applications & services, Access governance, Operations, Insights and Administration. Check the icons, titles, descriptions and destinations. Try Tab and Enter, then repeat with a narrow window. Look for clipping, sideways scrolling or missing icons.
2. Open People Management, Organization and Roles & eligibility from People. Check the policy and report libraries. Under Add application, confirm all four single sign-on choices are visible. Compare with the separate single sign-on screen.
3. Repeat with an account that has fewer permissions. Its tiles should follow the access granted to that account. Report missing or unexpected options with the account role and screen name.
4. Check that the console uses Vortid service names consistently in System Administration, status messages and request details.
5. If you upgraded, confirm the original URL, users, applications, MFA and request history. Check the same records after a stop and restart.

## Smoke test

| Area | What to try | Expected result |
| --- | --- | --- |
| First sign-in | Replace the temporary administrator password and enroll a passkey or authenticator. Sign out and back in. | The new password and chosen factor work. SMS appears only with an enabled, configured Twilio integration. |
| People | Create a synthetic person and search by surname. | The person has a single profile with the expected attributes. |
| Applications & services | Choose Add application. Open SAML 2.0, OpenID Connect, OAuth 2.0 and WS-Federation in turn. | Each choice opens the corresponding configuration form above the installed connector workflow or on its own page. |
| Federation | Register a sandbox application with its exact callback and mappings. Use discovery or XML metadata as appropriate. Test an assigned and an unassigned user. | Only users entitled by the provisioning rule gain access. Check required claims and any just-in-time setup at the receiving application. OAuth tests delegated API access. |
| Request center | Search by request type and submission dates. Expand a request, inspect its operations and try a safe failed step on disposable data. | Status icons distinguish successes, failures, work in progress and mixed outcomes. Details include identifiers and errors. Check the target before retrying a partial operation. |
| System Administration | Inspect resource usage, configure a sandbox SMTP sender and alert recipients, and test log levels with a private SIEM collector. | Resource figures and configured settings persist. Check the destination for the intended events. Avoid sending real personal data. |
| Persistence | Record your test user, request and application. Stop, start and verify the installation. Repeat after a supported upgrade. | The same records and administrator access remain available. |

This is a beta. Compatibility with your service provider, passkey device, mail service, SMS service, SIEM and directory needs testing in your environment. Keep a working administrator session while changing authentication policy.

## Report a problem

[Open a public issue](https://github.com/myidselfverify/VORTID-Tester-Releases/issues/new/choose) for ordinary bugs. Include the release tag, fresh install or upgrade path, Linux and Docker Compose versions, browser, steps, expected and actual behavior, and a sanitized error message. Give one reproducible problem per issue.

Never post passwords, tokens, private hostnames, names, email addresses, full logs, backups, QR codes, screenshots with personal data or configuration exports. Send security-sensitive reports privately to your test coordinator.

[Installation, updates and rollback](README.md)
