The component must have `.async.ts` and require using webpack 

`{ path: '/about', loader: () => require('./about/about')('About') }`

the `.async.ts` will let webpack know that the file should return a function that returns a promise. The function takes a namespace for the component. Also see [es6-promise-loader](https://github.com/gdi2290/es6-promise-loader)