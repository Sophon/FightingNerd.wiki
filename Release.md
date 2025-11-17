### Creating a new `bot` release

1. starting from up-to-date `dev` 
2. switch to the release branch
```bash
git checkout release_bot
```
3. replace everything with dev's version - no merge conflicts possible
```bash
git rm -rf .
git checkout dev -- .
```
4. commit the new release
```bash
git add .
git commit -m "${VERSION}"
```
5. push and trigger deployment
```bash
git push origin release_bot
```