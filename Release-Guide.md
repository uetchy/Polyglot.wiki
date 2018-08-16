Build production script

```
npm install
npm run build
```

Update version number in

- `package.json`
- `Polyglot.safariextension/Info.plist`
- `docs/manifest.plist`

Commit and tag new release

```
git commit -m 'release: vX.X.X'
git tag vX.X.X -am 'vX.X.X'
git push
```