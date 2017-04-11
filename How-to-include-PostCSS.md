Install `postcss-loader` package.

```npm install --save-dev postcss-loader```

Add `postcss-loader` to each stylesheet file format using in your project `config/webpack.common.js` (you should change it in `config/webpack.dev.js`, `config/webpack.prod.js` and in `config/webpack.test.js` as well). It will look like this:
```js
module.exports = {
  module: {
    loaders: [
      {
        test: /\.css$/,
        loaders: ['to-string-loader', 'css-loader', 'postcss-loader']
      },
      {
        test: /\.(sass|scss)$/,
        loaders: ['to-string-loader', 'css-loader', 'postcss-loader', 'resolve-url-loader', 'sass-loader']
      },
      {
        test: /\.styl$/,
        loaders: ['to-string-loader', 'css-loader', 'postcss-loader', 'resolve-url-loader', 'stylus-loader']
      },
    ]
  }
}
```

Next make a file in the root of the project with the title `postcss.config.js` and add you postcss plugins as required.

An example `postcss.config.js`
```javascript
module.exports =  {
  plugins: [
    require('postcss-smart-import')(),
    require('postcss-cssnext')(),
    require('postcss-apply')(),
    require('postcss-responsive-type')()
  ]
};

```

Learn more about the postcss-loader [here](https://github.com/postcss/postcss-loader)