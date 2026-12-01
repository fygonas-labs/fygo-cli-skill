# Photo task routing

Use for library statistics, filtered search, AI semantic search and sampled previews.
Read the Photos reference after selecting a command.

## 1. Authentication

Photos reuses the current profile's proxy session. Without a valid session,
follow `../oauth.md`: the Agent generates the authorization link, the user
authorizes in their browser and sends back the code, and the Agent completes
the exchange. The user needs no terminal; credentials and consent stay in the browser.

For multiple devices, select `--profile`, `--host` and `--port` explicitly.
Sessions are not interchangeable across devices.

## 2. Scenarios

### Library scope and size

```bash
fygo-cli photos folders
```

Summarize returned photo/video counts per scanned folder. Photos indexes only
folders added to scanning; filesystem image counts are not library index counts.

### Filtered search and counts

```bash
fygo-cli photos search Beijing --limit 20
fygo-cli photos search IMG --filter file_type=photo --limit 20
```

Report the response's `total` as the full match count; `list` is the returned
sample. For previews, choose a few representative results and call
`photos preview <id> --size m`, rather than fetching every original.

### Natural-language AI search

Use a named command to check model readiness and search automatically:

```bash
fygo-cli photos magic-search "sunset at the beach"
fygo-cli photos search "sunset at the beach" --ai
```

Both forms support `--exclude-filter name=value`, reject `--filter` / `--limit`, and need no
`--yes`. HTTP or business errors cause a nonzero exit status. Stop if the model is not ready
or does not support the query language. Results are in `list`; report only its returned
length and select IDs for previews.

For generic `photos request` diagnostics, check `httpStatus` in `200..299` and
`response.code == 0` yourself. The raw list is at `response.data.list`.
See the Photos reference for the full contract.

### Sampled previews

```bash
fygo-cli photos preview <id> --size m
fygo-cli photos preview <id> --size o
```

Prefer medium previews; use `--size o` only when the user asks for originals.

## 3. Counts and links

| Result | Meaning | Caveat |
| --- | --- | --- |
| Filtered search `total` | All matches | Not the current `list` length |
| AI `list` length | Returned count | Not an exact total without `total` |
| `previewUrl` | Thumbnail, original or video preview | Browser usually needs a signed-in Fygo cookie |

Keep secure-store tokens private and preserve the CLI's sensitive-URI redaction.

## 4. Stop and clarify

Clarify exact-count requests when AI results lack `total`, public-preview
requests without browser authentication, and preview-only tasks that would
fetch every original. Stop on non-2xx `httpStatus` or nonzero `response.code`.

Read [photos.md](../photos.md) for fields, filters and AI endpoints. For device differences, verify the actual target and record unsupported or untested behavior; a different device's success does not establish compatibility.
