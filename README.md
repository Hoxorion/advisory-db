# Hoxorion advisory database

[![Checks][checks-image]][checks-link]
[![License: CC0-1.0][license-image]][license-link]
[![Advisories][site-image]][site-link]

<a href="https://feitonobrasil.dev.br">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://selo.feitonobrasil.dev.br/en/branco-colorido/1x.svg">
    <img src="https://selo.feitonobrasil.dev.br/en/colorido/1x.svg" alt="Made in Brazil" height="40">
  </picture>
</a>

Security advisories for packages in the [Hoxorion registry](https://hoxorion.org/packages),
modelled on [RustSec](https://rustsec.org). `hxn audit` reads it, and so do `hxn add`,
`update` and `build`, which warn when an installed version is affected. Every advisory is also
shown on [hoxorion.org/advisories](https://hoxorion.org/advisories) and on its package's page.

## Reporting a problem

- **In a package you maintain:** publish the advisory from the
  [panel](https://hoxorion.org/panel/advisories). It goes live at once.
- **In someone else's package:** use **File an advisory about this package** on the
  package's page. An official Hoxorion account reviews it before it is published.
- **A flaw that is not public yet**, or one in Hoxorion itself: do not open an issue. Write to
  contato@nullsablex.com and wait for a fix before going public.

Pull requests are welcome too, as with RustSec:

1. Add your advisory to the package's file (create it at the package's path if there is none),
   with `id = "HXN-0000-0000"` and `url = "https://hoxorion.org/advisories/HXN-0000-0000"`.
   Edits to an existing advisory change it in place.
2. The checks must pass and a maintainer must approve.
3. Once merged, the registry takes the advisory in, gives it its code and opens a pull request
   that writes the file back with it. The advisory then shows on the site and in `hxn audit`.

The registry writes here through pull requests too, from a branch `registry/<path>`: they
merge themselves once the checks pass, since what they carry was already reviewed on the site.

## Layout

One TOML file per package, at the package's path in the
[package index](https://github.com/Hoxorion/registry-index):

| name | file |
|---|---|
| 1 or 2 characters | `1/a.toml`, `2/ab.toml` |
| 3 characters | `3/a/abc.toml` |
| 4 or more | `st/re/streamer.toml` |
| owned (`handle/name`) | `@handle/name.toml` |

A package with nothing to report has no file.

## A package's file

```toml
package = "streamer"

[[advisories]]
id = "HXN-2026-0001"
package = "streamer"
kind = "vulnerability"
severity = "critical"
cvss = "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H"
title = "Long object names overflow the server's buffer"
description = """
CreateDynamicObject copies the name into a fixed buffer without checking its length.
A script that passes player input there lets a player run code on the server.
"""
categories = [ "memory-corruption", "code-execution" ]
keywords = [ "objects", "buffer" ]
aliases = [ "CVE-2026-12345" ]
related = [ "HXN-2026-0002" ]
platforms = [ "windows-x86", "linux-x86" ]
parts = [ "plugins", "includes" ]
functions = [ "CreateDynamicObject" ]
patched = [ "^1.2.4", ">=2.0.1" ]
unaffected = [ "<1.0.0" ]
links = [ "https://github.com/owner/streamer/security/advisories/GHSA-2c4f-6h8j-9mpq" ]
published = "2026-12-26"
url = "https://hoxorion.org/advisories/HXN-2026-0001"

[unmaintained]
since = "2023-06-10"
automatic = true
```

### Advisory keys

| key | required | meaning |
|---|---|---|
| `id` | yes | `HXN-YYYY-NNNN`, given by the registry when it publishes; never reused. A pull request adding an advisory uses `HXN-0000-0000` |
| `package` | yes | the package, as in the index |
| `kind` | yes | `vulnerability`, `unsound` (can misbehave, with no known attack), `unmaintained` (declared by the authors) or `notice` |
| `severity` | for a vulnerability | `low`, `medium`, `high` or `critical`; only a vulnerability has one |
| `cvss` | no | a CVSS 3.1 base vector. When present, `severity` is the band of its score (0.1–3.9 low, 4.0–6.9 medium, 7.0–8.9 high, 9.0–10 critical) |
| `title`, `description` | yes | one line, and the details: what goes wrong, who is exposed, what to do |
| `categories` | no | `authority-bypass` (a player gets to decide what only the server should), `code-execution`, `crypto-failure`, `denial-of-service`, `file-disclosure`, `format-injection`, `memory-corruption`, `memory-exposure`, `privilege-escalation`, `thread-safety` |
| `keywords` | no | up to 8, lowercase letters, digits and `-` |
| `aliases` | no | the same problem elsewhere: `CVE-…`, `GHSA-…`, `RUSTSEC-…` (up to 8) |
| `related` | no | other `HXN-` advisories about the same cause (up to 8) |
| `platforms` | no | `windows-x86`, `linux-x86`, `linux-x64`. Absent: every platform. `hxn` skips an advisory on a platform the machine does not run |
| `parts` | no | the parts of the package with the flaw, by the folder they install into: `plugins`, `gamemodes`, `filterscripts`, `npcs`, `includes`, `scriptfiles`. Absent: the whole package. A flaw in `includes` was compiled into every script that uses it, so updating is not enough: `hxn` and the site say to compile those scripts again |
| `functions` | no | the natives or functions that expose the flaw (up to 32), so a script that does not call them can be judged safe |
| `patched` | no | requirements the fixed versions meet. Absent: no fix yet |
| `unaffected` | no | requirements of versions that never had the flaw |
| `links` | no | up to 8 `https://` references |
| `published` | yes | `YYYY-MM-DD` |
| `withdrawn` | no | `YYYY-MM-DD`, set when the advisory turned out wrong. It stays in the file so tools learn it is gone, and it no longer affects anything |
| `url` | yes | `https://hoxorion.org/advisories/<id>` |

A key that does not apply is left out (TOML has no null). An unknown key fails the checks, so
a misspelt key is never silently ignored.

### Which versions are affected

A version is affected unless it meets one of the `patched` or `unaffected` requirements.
Requirements are read as Cargo reads them: comparators `=`, `>=`, `<=`, `>`, `<`, `~` and `^`
(a bare version is `^`), joined by `,` when all must hold (`>=1.0.0, <1.4.2`). Pre-release
tags are ignored when comparing, which errs on the side of reporting.

### The unmaintained mark

`[unmaintained]` is written by the registry, not by people: a package with no new version for
3 years and 6 months gets it (`automatic = true`), and a new version takes it away. `hxn`
reports it without failing. Authors who abandon a package say so with an advisory of kind
`unmaintained` instead.

## What `hxn audit` does

It reads every registry dependency pinned in `package.lock` and fails when one has a
vulnerability that affects its version on this platform. Other kinds and the unmaintained mark
are reported only. Without network it falls back to the copy kept from the last run, and says
so. `HXN_ADVISORY_DB` points it at a mirror or a local copy (a URL or a folder).

## Checks

Every pull request runs `hoxorion-advisory-check` (in
[Hoxorion/.github](https://github.com/Hoxorion/.github/tree/master/tools/advisory-check)). It
reads each file as the registry and `hxn` do. It checks the path, the keys, the id and date
formats, the requirements, the links, and that a CVSS score agrees with its severity. The
registry, `hxn` and the checker are all tested against the same samples
([contracts](https://github.com/Hoxorion/.github/tree/master/contracts)), so they cannot
disagree on the format.

## License

The advisories are dedicated to the public domain under [CC0-1.0](LICENSE), as RustSec's are:
any tool or database may copy them without asking.

[checks-image]: https://github.com/Hoxorion/advisory-db/actions/workflows/checks.yml/badge.svg
[checks-link]: https://github.com/Hoxorion/advisory-db/actions/workflows/checks.yml
[license-image]: https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg
[license-link]: https://creativecommons.org/publicdomain/zero/1.0/
[site-image]: https://img.shields.io/badge/advisories-hoxorion.org-0b7285.svg
[site-link]: https://hoxorion.org/advisories
