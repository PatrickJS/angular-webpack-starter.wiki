Install `pug` and `pug-html-loader` packages.

```npm install --save-dev pug pug-html-loader```

Add `pug-html-loader` to `config/webpack.common.js`.
```js
module.exports = {
  module: {
    loaders: [
      { 
        test: /\.(pug|jade)$/, 
        loader: 'pug-html-loader' 
      }
    ]
  }
}
```

Use `.pug` template in component.
```ts
@Component({
  selector: 'app',
  templateUrl: './app.template.pug'
})
```