# Hoxorion advisory database

Security advisories for packages in the Hoxorion registry, read by `hxn audit`.

This repository is written by the registry: do not open pull requests with advisories.
To report a problem in a package, use its page on https://hoxorion.org (Report an
advisory about this package). Maintainers publish on their own packages from the panel.

## Layout

One JSON file per package, at the same path as the package in the registry index plus
`.json` (`ab/cd/abcdef.json`, `3/x/xyz.json`, `@handle/name.json`):

```json
{
  "package": "name",
  "advisories": [
    {
      "id": "HXN-2026-0001",
      "kind": "vulnerability",
      "severity": "high",
      "title": "...",
      "description": "...",
      "patched": ["^1.2.4", ">=2.0.1"],
      "unaffected": ["<1.0.0"],
      "links": ["https://..."],
      "published": "2026-12-26",
      "withdrawn": null,
      "url": "https://hoxorion.org/advisories/HXN-2026-0001"
    }
  ],
  "unmaintained": { "since": "2023-06-10", "automatic": true }
}
```

`kind` is `vulnerability`, `unsound`, `unmaintained` or `notice`. A version is affected
unless it satisfies a `patched` or `unaffected` requirement. `unmaintained` appears when
the package had no new version for 3 years and 6 months.
