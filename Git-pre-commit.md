# Pre-Commit

Git lets you execute a script before committing. Use the `tools/pre-commit` to check your code before committing. This will format it correctly.

To use:

```bash
$ ln tools/pre-commit .git/hooks/
```

Linking the file will automatically apply any changes that are made.