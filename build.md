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

gapi build --bundle-modules

The application will be inside `./dist/main.js` as usual
