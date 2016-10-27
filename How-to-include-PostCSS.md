Install `postcss-loader` package.

```npm install --save-dev postcss-loader```

Add `postcss-loader` to each stylesheet file format using in your project `config/webpack.common.js`. It will look like this:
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

Add next rows in `config/webpack.common.js` (after `modules` object).
```js 
postcss: function () {
      return [
        require('autoprefixer')
      ];
    },
```