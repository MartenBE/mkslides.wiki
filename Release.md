# How to create a release

```bash
poetry run bumpver update --patch --allow-dirty
poetry build
poetry publish
# Create release manually on GitHub (todo: automate this)
```