## Intro
Lets quickly introduce ourselves to Webpack DLL with a simple and conscise snippet from [this](https://robertknight.github.io/posts/webpack-dll-plugins/) article:

> Webpack's Dll and DllReference plugins are a way to split a large JavaScript project into multiple bundles which can be compiled independently. They can be used to optimize build times (both full and incremental) and improve caching for users by putting code which changes infrequently into separate "library" bundles. The term 'Dll' is short for Dynamically Linked Library which is a feature for native Windows applications that solves the same problem.

DLL is pre-configured for this project and it creates two dll bundles inside `dll` directory (`polyfills.dll.js` & `vendor.dll.js`) when starting project using either of following commands:

* npm run start
* npm run start:hmr

## How DLL is implemented?
DLL is implemented in this project using [webpack-dll-bundles-plugin](https://github.com/shlomiassaf/webpack-dll-bundles-plugin) by [@shlomiassaf](https://github.com/shlomiassaf).

If you look inside `webpack.dev.js` for plugin configuration (DllBundlesPlugin)

There are 3 properties to configure:

1. **bundles:**
An object with key's representing bundle names, value is an array of all packages to include in that bundle.

2. **dllDir:**
The directory to store dll file.

3. **webpackConfig:**
Webpack config object/factory or the path to it

Complete dll configuration from `webpack.dev.js` is shown here:

```js
new DllBundlesPlugin({
    bundles: {
      polyfills: [
        'core-js',
        'zone.js',
      ],
      vendor: [
        '@angular/platform-browser',
        '@angular/platform-browser-dynamic',
        '@angular/core',
        '@angular/common',
        '@angular/forms',
        '@angular/http',
        '@angular/router',
        '@angularclass/hmr',
        'rxjs',
      ]
    },
    dllDir: './dll',
    webpackConfig: webpackMerge(commonConfig({env: ENV}), {
      devtool: 'cheap-module-source-map',
      plugins: [] // DllBundlesPlugin will set the DllPlugin here
    })
  })
```

The plugin uses this configuration to fire up a new webpack instance and bundle the dll's.

This is usually the same as your current configuration without plugins.

See more info [here](https://github.com/shlomiassaf/webpack-dll-bundles-plugin)