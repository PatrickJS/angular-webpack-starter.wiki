`npm install pug-loader`  

```js
module.exports = {
  module: {
    loaders: [
      { test: /\.pug$/, loader: 'pug-loader' }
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