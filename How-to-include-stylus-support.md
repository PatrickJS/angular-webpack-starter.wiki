```npm install --save-dev stylus stylus-loader```
```js
module.exports = {
  module: {
    loaders: [
      {
        test: /\.styl$/,
        loaders: ['css-to-string', 'css?sourceMap', 'resolve-url', 'stylus']
      },
    ]
  }
}
```
```ts
@Component({
  styleUrls: [
    './app.style.styl'
  ],
})
```
