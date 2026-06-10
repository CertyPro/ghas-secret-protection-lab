# Push protection policy (template)

## Requirement
Push protection is enabled on all repositories so detected secrets are blocked at
commit and push time, before they reach the repository.

## Bypasses
- A contributor may bypass only with a recorded reason: false positive, used in
  tests, or will fix later.
- Bypasses are surfaced to security managers and reviewed.
- Repeated or unjustified bypasses are followed up.

## What never happens
- Disabling scanning to force a push.
- Committing a secret to a different path to evade detection.

## Outcome
Most secret leaks are prevented at source; secret scanning alerts then catch
anything historical.
