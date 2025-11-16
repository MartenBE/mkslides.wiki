# How to create a release

```bash
uv run bumpver update --patch --allow-dirty
rm -rf dist
uv build
uv publish
```