```npm install --save-dev stylus stylus-loader```
```js
module.exports = {
  module: {
    rules: [
        {
           test:/\.styl$/,
           use: ['to-string-loader', 'css-loader', 'stylus-loader'],           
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
