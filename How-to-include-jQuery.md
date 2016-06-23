`npm install jquery --save-dev`  
`typings install dt~jquery --save --global`  



```es6
  plugins: [
    new webpack.ProvidePlugin({
      jQuery: 'jquery',
      $: 'jquery',
      jquery: 'jquery'
    })
  ]
```