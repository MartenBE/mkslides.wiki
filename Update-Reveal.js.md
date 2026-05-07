```bash
git switch -c update-revealjs-<tag>
cd src/mkslides/assets/reveal.js/
git fetch --tags
git tag | tail -n 5
git checkout <tag>
cd ..
git commit -am "Updated RevealJs"
```
