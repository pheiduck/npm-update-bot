# NPM Update Bot

GitHub Composite Action for automatically updating NPM dependencies using [npm-check-updates](https://github.com/raineorshine/npm-check-updates).

Supports configurable dependency exclusions, Node.js versions, commit messages, and cryptographically SSH-signed commits.

## Usage

```yaml
name: NPM Update Bot

on:
  schedule:
    - cron: "0 0 * * 6"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          ref: main

      - name: Update NPM dependencies
        uses: pheiduck/npm-update-bot@main
        with:
          branch: main
          ssh-private-key: ${{ secrets.NPM_UPDATE_BOT_SSH_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `branch` | No | `main` | Target branch |
| `reject` | No | `""` | Comma-separated dependencies to exclude |
| `commit-message` | No | `chore(deps): update npm dependencies` | Git commit message |
| `node-version` | No | `lts/*` | Node.js version |
| `ssh-private-key` | Yes | — | SSH private key used for commit signing |

## SSH Commit Signing

This action uses Git SSH signing to cryptographically sign generated commits.

1. Generate an SSH key pair dedicated to commit signing.
2. Add the public key to GitHub under **Settings → SSH and GPG keys → New SSH key**.
3. Select **Signing Key** as the key type.
4. Store the private key in your repository's Actions secrets as `NPM_UPDATE_BOT_SSH_KEY`.
5. Pass the secret to the action using the `ssh-private-key` input.

GitHub will display the commit as **Verified** when the signing key and commit identity are correctly configured.

## Permissions

The calling workflow requires:

```yaml
permissions:
  contents: write
```

The checkout step must retain credentials that allow pushing to the target repository.

## License

MIT
