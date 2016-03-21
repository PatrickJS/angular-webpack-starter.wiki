`npm install node-sass sass-loader --save-dev`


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
if you want global css support then on the top level component remove encapsulation and include the scss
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