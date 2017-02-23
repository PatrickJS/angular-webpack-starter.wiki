Run
```bash
npm install --save-dev sass-loader css-to-string-loader  resolve-url-loader file-loader url-loader node-sass css-loader@^0.25.0
npm install --save bootstrap-sass ng2-bootstrap
```


Edit `config/webpack.common.js` by adding this code to the loaders section:

```javascript
       {
             test: /\.scss$/,
             loaders: ['raw-loader', 'sass-loader']
    },
    { 
              test: /\.(woff2?|ttf|eot|svg)$/, 
              loader: 'url-loader?limit=10000' 
    },
```

_On version 5.2.0 there's already a `scss` loader, so you just need to add the fonts loader right below it._


Rename `src/app/app.component.css` to `src/app/app.component.scss` and add the following line to `src/app/app.component.scss`:
```css
@import "~bootstrap-sass/assets/stylesheets/bootstrap";
```

You may have to set the font path before the import statement to `$icon-font-path: '~bootstrap-sass/assets/fonts/bootstrap/';`. See also:
https://stackoverflow.com/questions/40526233/angular2-bootstrap-sass-compilation-error-using-angular-cli


Change file `src/app/app.component.css` to use `.scss` instead of `.css` file:
```ts
...
  styleUrls: [
    './app.component.scss'
  ],
...
```

To use directives from `ng2-bootstrap` we can simply import them into app.module.ts:
```ts
import { AlertModule, DatepickerModule } from 'ng2-bootstrap';
....
imports: [
  ...,
  AlertModule.forRoot(),
  DatepickerModule.forRoot()
],
...
```
After that you can use the components everywhere in your application.
Example for `src\app\home\home.component.ts`:

```ts
export class Home {
  // Set our default values
  localState = { value: '' };
  date: Date = new Date();
...
```

In `home.template.html` we add:
```html
<alert type="info">Hello from ng2-bootstrap  {{ date.toDateString() }}</alert>
<div style="display:inline-block; min-height:290px;">
  <datepicker [(ngModel)]="date" showWeeks="true"></datepicker>
</div>
```

Now you should be able to use ng2-bootstrap directives, styles from Bootstrap and also Glyphicons.