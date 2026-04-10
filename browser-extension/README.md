# FP Public Assets

This repository hosts the public browser-extension artifacts used by FamilyPulse managed installs.

## Expected files

- `FP.Chromium.Managed.crx`
- `updates.xml`

## Expected base URL

```text
https://<your-github-user>.github.io/fp-public-assets/browser-extension
```

## Expected update manifest URL

```text
https://<your-github-user>.github.io/fp-public-assets/browser-extension/updates.xml
```

## Notes

- Keep the CRX filename stable so browser policy and update-manifest generation stay simple.
- The main FamilyPulse source repository can remain private while this repo stays public.
- Replace `<your-github-user>` with the actual GitHub account or organization that owns the public repo.
