# Homebrew Packaging

The live tap is [`ContractorKeith/homebrew-tap`](https://github.com/ContractorKeith/homebrew-tap),
published 2026-07-10. Users install with:

```bash
brew install ContractorKeith/tap/contractor-bid
```

`contractor-bid.rb` here is a synced copy of the published formula (v0.2.1). The tap repo
is the source of truth; keep this copy in sync when the tap changes.

## Cutting a new release into the tap

1. Tag and push the release (e.g. `v0.2.2`), and confirm the GitHub release exists.
2. In a clone of `ContractorKeith/homebrew-tap`, update the formula `url` to the new tag.
3. Compute and replace the `sha256`:

   ```bash
   curl -L https://github.com/ContractorKeith/contractor-bid/archive/refs/tags/vX.Y.Z.tar.gz \
     | shasum -a 256
   ```

4. Regenerate the Python resource blocks (the `--extra-packages=mcp` flag pulls in the
   optional MCP server dependencies):

   ```bash
   brew update-python-resources --extra-packages=mcp contractorkeith/tap/contractor-bid
   ```

5. Verify before pushing:

   ```bash
   brew install --build-from-source contractorkeith/tap/contractor-bid
   brew test contractor-bid
   brew audit --strict contractorkeith/tap/contractor-bid
   ```

6. Push the tap, then copy the final formula back here.

Notes:

- The formula depends on `poppler` so Homebrew users get PDF tools without extra steps.
- `pkgconf`/`rust` build deps and `openssl@3` are required because the mcp dependency
  tree includes `cryptography`, which builds from source inside the formula's virtualenv.
