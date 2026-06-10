# Responding to push protection

Push protection blocks a commit that contains a detected secret **before** it
reaches the repository.

When your push is blocked:

1. **Best case** - remove the secret from the commit, replace it with a reference
   to an encrypted secret or environment variable, and push again.
2. **If it is a false positive or test value** - you can bypass with a reason
   (it is a false positive, it is used in tests, or you will fix it later). A
   bypass is recorded and can raise an alert for security managers, so use it
   sparingly and honestly.
3. **Never** work around protection by committing the secret to a different file or
   disabling scanning to get the push through.

Push protection is prevention; secret scanning alerts are detection of what is
already there. You want both on.
