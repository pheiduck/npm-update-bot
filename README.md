
# NPM Update Bot

Reusable GitHub Composite Action for automatically updating
NPM dependencies using npm-check-updates.

## Usage

```yaml
- uses: pheiduck/npm-update-bot@main
  with:
    branch: main
    reject: package to reject
```

## Inputs

| Input | Default | Description |
|---|---|---|
| branch | main | Target branch |
| reject | package name | Dependencies to exclude |
| commit-message | npm: package updates | Commit message |
| node-version | lts/* | Node.js version |

## Permissions

The calling workflow requires:

```yaml
permissions:
  contents: write
```

## License

MIT
