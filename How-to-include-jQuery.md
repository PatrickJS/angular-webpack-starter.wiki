`npm install jquery --save-dev`  
`typings install jquery --save --ambient`  

if 2nd line of command didn't work try:

`typings install dt~jquery --global --save `


```es6
  plugins: [
    new webpack.ProvidePlugin({
      jQuery: 'jquery',
      $: 'jquery',
      jquery: 'jquery'
    })
  ]
```