# How to create a release

```bash
uv run bumpver update --patch --allow-dirty
uv build
uv publish
```