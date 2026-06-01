# Homebrew-Tap for public formulas

Personal Homebrew tap for CLIs published under `joern1811/*` (e.g. `ai`,
`secrets-helper`, `hpx`, `settle-up-gmail-handler`).

## Add the tap

```bash
brew tap joern1811/tap
```

## GitHub token

Some formulas pull release assets from private repositories. To install
those, export a fine-grained GitHub PAT with `Contents: Read` on the
respective repos:

```bash
# Owner-scoped (preferred): one fine-grained PAT per owner, max 1-year lifetime
export HOMEBREW_GITHUB_API_TOKEN_JOERN1811="github_pat_..."

# Fallback (used if no owner-scoped variable is set)
export HOMEBREW_GITHUB_API_TOKEN="github_pat_..."
```

Create the PAT at <https://github.com/settings/personal-access-tokens/new>:

- **Token type:** Fine-grained
- **Resource owner:** `joern1811`
- **Repository access:** Only select repositories → pick the private ones
  whose formulas you want to install
- **Repository permissions:** `Contents: Read`, `Metadata: Read`

Store the value in `pass`:

```bash
pass insert private/Development/Github/joern1811-ci/HOMEBREW_TAP_READ
```

## Install a formula

```bash
brew install joern1811/tap/ai
```
