# Revoke, rotate, remove

When a secret leaks, order matters. **Revoke first** - the leaked value must stop
working before anything else.

1. **Revoke** - invalidate the credential at the provider immediately. A secret
   that no longer works cannot be abused, even though it is still in history.
2. **Rotate** - issue a new credential and update the systems that need it
   (ideally from a secret manager or encrypted Actions secrets, not source).
3. **Remove** - remove the value from the codebase and, if required, from Git
   history. Removing from history alone is not enough: assume a committed secret is
   already compromised, so revoke regardless.
4. **Verify** - confirm the old value is dead and the new one works.
5. **Prevent** - enable push protection so the next attempt is blocked at commit
   time.

Common mistake: deleting the line and force-pushing without revoking. The old
value may already be cloned or cached. Always revoke.
