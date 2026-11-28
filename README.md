# release-kit

Reusable GitHub Actions workflow that publishes a tool's build artifacts to Cloudflare R2 for
[tools.clarksaben.com](https://tools.clarksaben.com).

## Using it

In the tool repo:

1. `tool.toml`: the listing (see the example below).
2. `.github/workflows/release.yml`: one build job per target, each uploading its files as an
   artifact named `target-<target>`, then:

   ```yaml
   publish:
     needs: [build-chrome]          # every build job
     uses: csaben/release-kit/.github/workflows/publish.yml@v1
     with:
       dry-run: ${{ github.ref_type != 'tag' }}
       version: ${{ github.ref_type != 'tag' && '0.0.0-dryrun' || '' }}
     secrets: inherit
   ```

3. Repo secrets `CLOUDFLARE_API_TOKEN` (R2 edit on the account) and `CLOUDFLARE_ACCOUNT_ID`.
4. Push a tag `vX.Y.Z`.

`csaben/tts-highlight` is the reference caller.

## tool.toml

```toml
name = "my-tool"                 # slug; R2 prefix and URL path
title = "My Tool"
tagline = "One line for the catalog card."
description = """Longer text for the tool page."""
icon = "assets/icon.png"         # path in the repo; optional
repo = "https://github.com/csaben/my-tool"
price_usd = 0                    # 0 = free; paid tools go through Stripe Checkout
notes = ["Shown on the download page."]

[targets.macos]                  # one table per target-<name> artifact
label = "macOS (Apple silicon)"
install = "Open the dmg and drag the app to Applications."
signed = false
signing_note = "Unsigned: right-click > Open the first time."
```

Targets are free-form names (`macos`, `windows`, `linux`, `chrome`, `android`, ...). Each
`target-<name>` artifact must have a matching `[targets.<name>]` table.

## What it writes (bucket `clarksaben-tools`)

```
tools/index.json                                  catalog: every tool, all versions (no-cache)
tools/<name>/latest.json                          latest version + files (no-cache)
tools/<name>/icon.<ext>
tools/<name>/<version>/<target>/<file>            immutable
```

Re-publishing an existing version fails unless you pass `overwrite: true`.
