# Secret scanning alert closure reasons

When you close a secret scanning alert, choose the reason that matches reality. The
reason is an audit record, so be honest.

- **Revoked** - the secret has been revoked at the provider. This is the right
  choice for a real leaked secret you have remediated.
- **False positive** - the detected string is not actually a secret.
- **Used in tests** - the value is a non-functional test or sample value (like the
  fake tokens in this repo).
- **Won't fix** - you accept the risk and will not act. Use rarely and document why.

Order of operations for a real secret: revoke and rotate first, then close the
alert as **Revoked**. Closing an alert does not revoke the secret - only the
provider can do that.
