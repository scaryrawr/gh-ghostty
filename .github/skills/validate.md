---
name: validate
description: Lint and validate the gh-ghostty bash script with shellcheck.
---

# Validate gh-ghostty

Run `shellcheck` on the extension script to catch common bash issues:

```sh
shellcheck gh-ghostty
```

A clean run (exit code 0, no output) means the script passes. Report any warnings or errors found.
