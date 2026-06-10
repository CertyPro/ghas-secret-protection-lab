# Custom pattern policy (template)

Built-in secret scanning detects known provider formats. For organisation-specific
tokens, define **custom patterns**.

## When to add a custom pattern
- Internal token formats (service tokens, signing keys) not covered by partners.
- Training detection, for example the Certy fake token in this course.

## Defining a pattern
- Give it a clear name and a regular expression. For the training token:
  `GHAS_TRAINING_FAKE_TOKEN_DO_NOT_USE_[0-9]+`
- Test it in dry-run before enabling, to gauge false positives.
- Once published, it can also enforce push protection.

## Good practice
- Keep patterns specific to avoid noise.
- Review match volume after enabling.
- Document each pattern's owner and purpose.
