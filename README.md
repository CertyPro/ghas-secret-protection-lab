# GHAS Secret Protection Lab

> ## ⚠️ Training only - all secrets here are FAKE and invalid
> Every "secret" in this repository is clearly-marked, non-working training data
> (for example `GHAS_TRAINING_FAKE_TOKEN_DO_NOT_USE_1234567890`). There are no real
> credentials here. Never commit real secrets to any repository.

Focused practice for **GH-500 domain 1.0 - Configure and manage secret scanning**
(also the newer "Secret Protection"), by [Certy](https://github.com/CertyPro).

## What you will learn

- Enable secret scanning and push protection.
- Read and interpret secret scanning alerts and validity checks.
- Use push protection, and the justified-bypass flow.
- Create a **custom pattern** (real secret scanning only flags real provider
  formats, so a custom pattern is how you safely detect the fake training token).
- Close a secret alert with the correct reason, and document revoke/rotate/remove.
- Understand public vs private repository behaviour.

## How to use

1. Click **Use this template**, make it public, and clone it.
2. Work through [`labs/`](labs/) (six labs).
3. Use the fake samples in [`safe-fake-secrets/`](safe-fake-secrets/), the
   [`remediation/`](remediation/) guides, and the [`policies/`](policies/)
   templates. Record decisions in an `answers/` folder you create.

## Contents

- `safe-fake-secrets/` - clearly-fake example secret files to practise on.
- `remediation/` - revoke/rotate/remove, push-protection response, alert closure.
- `policies/` - secret scanning, push protection, and custom-pattern policies.
- `.github/workflows/secret-hygiene-check.yml` - a simple hygiene reminder check.

## Links

- Free GH-500 course and mock exam: https://certy.pro
- Course content: https://github.com/CertyPro/certy-ghas-course-content
- Integration lab: https://github.com/CertyPro/ghas-vulnerable-app-lab

## Licence

[MIT](LICENSE).
