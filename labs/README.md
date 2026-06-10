# Labs

Six labs for secret protection. Do them in your own public copy. Record decisions
in an `answers/` folder you create.

## lab-01 - Enable secret protection
In Settings > Code security, enable secret scanning, push protection, and validity
checks. Note what is free on public vs private repos.

## lab-02 - Understand secret alerts
Open the Security tab > Secret scanning. Learn the parts of an alert: the secret
type, the location, validity (active or not), and the closure reasons.

## lab-03 - Push protection
Try to commit a value that matches a real provider format and see the push
blocked. Practise the bypass-with-reason flow and read
`remediation/push-protection-response.md`. (Do not use a real secret.)

## lab-04 - Custom secret patterns
The fake training token is not a real provider format, so default scanning ignores
it. Add a custom pattern `GHAS_TRAINING_FAKE_TOKEN_DO_NOT_USE_[0-9]+` (see
`policies/custom-pattern-policy.md`), then watch alerts appear for the files in
`safe-fake-secrets/`.

## lab-05 - Remediate a leaked secret
Walk the revoke / rotate / remove flow in `remediation/revoke-rotate-remove.md`.
Write an `answers/incident-001.md` describing what you would do for a real leak.

## lab-06 - Alert closure reasons
Close each custom-pattern alert with the correct reason (these are **Used in
tests**). See `remediation/alert-closure-reasons.md`.

## Deliverables
`answers/incident-001.md`, a completed `policies/secret-scanning-policy.md` adapted
for your org, and `answers/push-protection-decision.md`.
