#### a. Install the following dependencies:
```bash
npm install css-to-string-loader resolve-url-loader --save-dev 
npm install bootstrap-sass ngx-bootstrap --save 
```

#### b. SKIP THIS if you are on v5.2.0. 
For versions < 5.2.0, you might need to edit `config/webpack.common.js` by adding this code to the loaders section:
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
#### c. Edit app.component.css
Rename `src/app/app.component.css` to `src/app/app.component.scss` and add the following lines to `src/app/app.component.scss`:
```css
$icon-font-path: '~bootstrap-sass/assets/fonts/bootstrap/';
@import "~bootstrap-sass/assets/stylesheets/bootstrap";
```

Note: The font path has to be set before the import statement to `$icon-font-path: '~bootstrap-sass/assets/fonts/bootstrap/';`. See: https://stackoverflow.com/questions/40526233/angular2-bootstrap-sass-compilation-error-using-angular-cli

#### d. Edit app.component.ts

Change file `src/app/app.component.ts` to use `.scss` instead of `.css` file:
```ts
...
  styleUrls: [
    './app.component.scss'
  ],
...
```

#### e. Use ngx-bootstrap components in the app
To use directives from `ngx-bootstrap` we can simply import them into app.module.ts:
```ts
import { AlertModule, DatepickerModule } from 'ngx-bootstrap';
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
  public localState = { value: '' };
  public date: Date = new Date();
...
```

In `home.component.html` we add:
```html
<alert type="info">Hello from ng2-bootstrap  {{ date.toDateString() }}</alert>
<div style="display:inline-block; min-height:290px;">
  <datepicker [(ngModel)]="date" showWeeks="true" name="datepicker"></datepicker>
</div>
```

Now you should be able to use ngx-bootstrap directives, styles from Bootstrap and also Glyphicons.