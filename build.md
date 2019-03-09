Building to single bundle

```bash
gapi build
```


You can find your files inside ./dist/main.js

Starting builded app

```bash
node ./dist/main.js
```

This will not build your node_modules!


# Bundling `node_modules`

```bash
gapi build --bundle-modules
```

### You can start application with bundled modules
```bash
gapi start --local --parcel --bundle-modules
```
