# IT-Tools for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[IT-Tools](https://github.com/CorentinTh/it-tools) — a collection
of 80+ handy online tools for developers (token and password
generators, hash and encoding converters, JSON and regex testers,
date and network calculators, and more) — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database. Packaged from the
official IT-Tools container image,
`ghcr.io/corentinth/it-tools:2024.10.22-7ca5933` (package version
is 2024.10.22). Every tool runs locally in your browser, so your
input is never stored on the NAS; the server side is stateless
and no data volume is needed. Favorites and settings are kept in
your browser's local storage.

## License

IT-Tools is licensed under the **GPL-3.0** license (see
`upstream-LICENSE.txt`). There is no commercial carve-out in
the shipped image.

## First run

IT-Tools has no built-in login and no account is packaged:
anyone who can reach the port can open the tools. Use it only
on a trusted LAN and do not expose it beyond the LAN.

Only the web interface port is published (18134 → 80).

## Package contents

The submitted package (`it-tools-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide: `config.ini`, `it-tools-fe2131art.lang`,
`it-tools-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- IT-Tools project:
  https://github.com/CorentinTh/it-tools
