# Secret scanning policy (template)

A short policy template. Copy into your org or repo docs and adapt.

## Scope
All repositories owned by the organisation. Public repositories receive secret
scanning for free; private repositories require GitHub Secret Protection.

## Requirements
- Secret scanning is **enabled** on all repositories.
- Push protection is **enabled** on all repositories.
- Validity checks are **on**, so alerts show whether a detected secret is active.
- Custom patterns are defined for organisation-specific token formats.

## Handling alerts
- Triage within the SLA (see `alert-triage-sla` in the admin sim).
- For a real secret: revoke, rotate, remove, then close as **Revoked**.
- Bypasses of push protection are reviewed by a security manager.

## Roles
- Security managers review bypass and alert trends across the org.
- Repository admins ensure settings are not disabled.
