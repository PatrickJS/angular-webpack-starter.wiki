`npm install jquery --save`  
`npm install @types/jquery --save-dev`  


Add this to webpack.common.js
```es6
  plugins: [
    new webpack.ProvidePlugin({
      jQuery: 'jquery',
      $: 'jquery',
      jquery: 'jquery'
    })
  ]
```
Add this type to tsconfig.json
```json
   "types": [
      "jquery"
    ]
```
Add this line to main.browser.ts
```
import $ from 'jquery'
```

***

**Note:**

If you use vendor modules that depend on jQuery and if all of them don't use **the same jQuery version**, or if you use jQuery itself and a vendor module that depend **on a different jQuery version**, all these jQuery versions will be included in the generated vendor bundle.

To avoid this behaviour, you can add some logic to control which jQuery version(s) will be included, by using a [webpack null-loader](https://github.com/webpack/null-loader). 

`npm install null-loader --save-dev`

Here we prevent others jQuery versions than the [Foundation-sites](http://foundation.zurb.com/sites.html)'s one to be included :

```javascript
module: {
  ...
  loaders: [
    ...
    {
    test: /jquery\.js/,
    loader: 'null-loader',
    exclude: path.resolve('node_modules/foundation-sites/')
  }
}
```