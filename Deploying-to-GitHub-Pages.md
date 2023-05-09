Build the web app:

```
flutter build web
```

From the master branch, create a new `gh-pages` orphan branch:

```
git checkout --orphan gh-pages
```

Unstage all changes:

```
git reset
```

Commit the `build/web` directory:

```
git add build/web --force
git commit -m "Initial commit"
```

Push the changes:

```
git subtree push --prefix build/web origin gh-pages
```

Reference:

- https://gist.github.com/cobyism/4730490