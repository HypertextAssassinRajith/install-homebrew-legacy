# Install Legacy Homebrew Action

This GitHub Action installs a specific older version of Homebrew on macOS runners, bypassing the modern Homebrew 7.x+ installer that may not support older environments or specific requirements.

## Usage

Add this step to your GitHub Actions workflow:

```yaml
- uses: HypertextAssassinRajith/install-homebrew-legacy@v1.0.0
  with:
    version: '6.0.22'             # Optional: Homebrew git tag to install
    prefix: '${HOME}/homebrew'     # Optional: Installation directory
    disable-auto-update: 'true'    # Optional: Prevent Homebrew from auto-updating
```

### Example Workflow

```yaml
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - uses: HypertextAssassinRajith/install-homebrew-legacy@v1.0.0

      - name: Verify
        run: brew --version
```
