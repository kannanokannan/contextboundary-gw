# Security Policy

## Reporting

Use GitHub's private vulnerability reporting: open this repository's Security tab and select **Report a vulnerability**. Do not open a public issue for a security vulnerability.

## What to expect

Reports are reviewed on a best-effort basis. This open-source project is maintained by an individual. No deadline or financial reward is promised.

## Supported versions

The current `main` branch is supported. Security fixes are not backported to older tags.

## Scope

Code in this repository is in scope. Report vulnerabilities in third-party dependencies to the relevant upstream project.

## Gateway context

contextboundary-gw is a security-relevant component whose policy decisions are enforcement decisions. It is a self-hosted reference implementation, not a hosted service, and independent conformance review has not been undertaken.

## Fixed vulnerabilities

### R4 egress ceiling read from the request (fixed in v1.2.0)

- **Affected:** v1.1.0 and earlier.
- **Issue:** R4 compared a response's sensitivity with a ceiling read from the action's own `crossing_egress_tier`. A request could therefore claim a less restrictive ceiling, and response data more sensitive than the policy allows could be returned to the caller.
- **Fix:** v1.2.0 derives the ceiling from the calling identity's policy-bound endpoint (`identities[].endpoint`, ContextBoundary policy spec v0.4.0). A request can only tighten it.
- **Found by:** an external review of the specification (September 2026). Fixed 2026-12-01.
- **Exposure:** no known deployments of v1.1.0.
- **Regression test:** conformance scenario S-R4-05.
- **Action:** upgrade to v1.2.0.
