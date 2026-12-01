---
name: trim-photos
description: Browse photo folders, search photos with filters or natural-language AI, inspect details, and obtain thumbnail or original preview links.
---

# Photos

Photos reuses the current profile's system OAuth session through the native
Photos HTTP API proxy. Read `../reference/photos.md` for fields and
`../reference/workflows/photos-routing.md` for statistics, AI search and sampled previews.

## Rules

- Complete OAuth `login` first; Photos needs no separate app login or signature.
- `--filter` and `--exclude-filter` take repeatable `name=value` arguments.
- Preview sizes are `xxs`, `xs`, `s`, `m` and `o` (original).
- Preview URLs are absolute, but the browser usually still needs a signed-in Fygo cookie.
- Use `photos magic-search` or `photos search --ai` for natural-language AI search.
  Both check model readiness and need no `--yes`. Use `--exclude-filter`; `--filter` and
  `--limit` are unsupported. Report only the returned `list` length.
- Unwrapped endpoints use `photos request`; non-GET requests require confirmation by default.
- For generic `photos request`, inspect both `httpStatus` and `response.code`. Named commands validate responses and exit nonzero on failure.

## Commands

```bash
fygo-cli photos folders
fygo-cli photos search IMG --limit 20
fygo-cli photos search Beijing --filter file_type=photo
fygo-cli photos magic-search "sunset at the beach"
fygo-cli photos search "sunset at the beach" --ai
fygo-cli photos info <photoId>
fygo-cli photos preview <photoId> --size m
fygo-cli photos preview <photoId> --size o --open
```
