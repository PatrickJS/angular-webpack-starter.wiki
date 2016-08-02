Command line inside project folder where your existing package.json is:
`npm install node-sass sass-loader raw-loader --save-dev`

In webpack.common.js, search for "loaders:" and add this object to the end of the loaders array (don't forget to add a comma to the end of the previous object):
```js
{
  test: /\.scss$/,
  exclude: /node_modules/,
  loaders: ['raw-loader', 'sass-loader'] // sass-loader not scss-loader
}
```
Then in your component:
```js
@Component({
  styles: [ require('./filename.scss') ],
})
```
If you want global CSS support then on the top level component (likely app.component.ts) remove encapsulation and include the SCSS:
```typescript
import {ViewEncapsulation} from 'angular2/core';

@Component({
  selector: 'app',
  styles: [
    require('./bootstrap.scss')
  ],
  encapsulation: ViewEncapsulation.None,
  template: ``
})
class App {}
```