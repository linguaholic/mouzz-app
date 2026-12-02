# Security Policy

## Supported versions

Mouzz Pro is actively developed and ships frequently. Security fixes always
land in the **latest release**. Please update to the current version before
reporting an issue. You can see the newest version and release notes on the
[Releases page](https://github.com/linguaholic/mouzz-app/releases) and in the
[changelog](https://mouzz.dev/pro/changelog). The free Mouzz app updates
through the Mac App Store.

| Version        | Supported |
| -------------- | --------- |
| Latest release | ✅        |
| Older releases | ❌        |

## Verifying a download

Every Mouzz Pro installer is signed with a Developer ID and notarized by Apple.
You can check a downloaded installer in Terminal:

```bash
pkgutil --check-signature MouzzPro-<version>.pkg
spctl --assess --type install -v MouzzPro-<version>.pkg
```

Only download Mouzz Pro from this repository's Releases or from
[mouzz.dev](https://mouzz.dev).

## Reporting a vulnerability

Please report security issues **privately**. Do not open a public GitHub
issue for a vulnerability.

Email **support@mouzz.dev** with:

- A description of the issue and its impact
- Steps to reproduce (a proof of concept if you have one)
- Your Mouzz or Mouzz Pro version and macOS version

Mouzz is a solo indie project, so replies come from a real person (Marcel),
usually within a few days. We'll acknowledge your report, keep you posted on
the fix, and credit you once it's resolved if you'd like.

Thank you for helping keep Mouzz and its users safe.
