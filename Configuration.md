A configuration file is not required to run hueshift with default settings. However, it will make assumptions regarding the structure of your `fext` directory. Missing files or directories will not lead to hueshift error.
```
fext/
  engine/
  layouts/
  store/
    hooks/
    reducers/
  fext.config.js
  webpack.config.js
```

Usually your projects will need to extend the framework. You can create a `hueshift.config.js` file in the root folder and hueshift will automatically use it.

## Use different configuration file
You can specify the configuration file via command line using the `--config` flag.

**package.json**
```
"scripts": {
  "start": "hueshift --config hueshift.config.js"
}
```
