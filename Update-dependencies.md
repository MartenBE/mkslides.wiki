# Update dependencies

## Git submodules

```bash
cd src/mkslides/assets/reveal.js
git fetch --tags
git checkout <tag>
cd ../highlight.js
git fetch --tags
git checkout <tag>
cd ../../../..
git add src/mkslides/assets/reveal.js
git add src/mkslides/assets/highlight.js
git commit -m "Updated git submodules"
```

## Devenv and uv

```bash
devenv update
uv sync --upgrade
git add devenv.lock uv.lock
git commit -m "updated dependencies"
git push
```