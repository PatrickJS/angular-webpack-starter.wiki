`npm install jquery --save-dev`  
`typings install jquery --save --ambient`  



```es6
  plugins: [
    new webpack.ProvidePlugin({
      jQuery: 'jquery',
      $: 'jquery',
      jquery: 'jquery'
    })
  ]
```