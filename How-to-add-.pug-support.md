`npm install --save-dev pug pug-html-loader`  

```js
module.exports = {
  module: {
    loaders: [
      { 
        test: /\.pug$/, 
        loader: 'pug-html-loader' 
      }
    ]
  }
}
```

```ts
@Component({
  selector: 'app',
  template: require('./file.pug')
})
```