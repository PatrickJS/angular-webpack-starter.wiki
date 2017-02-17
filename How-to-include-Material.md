# Add material to [angular2-webpack-starter](https://github.com/AngularClass/angular2-webpack-starter) in three steps:


## a) Add material dependencies

- Step 1

`npm install --save @angular/material material hammerjs`

- Step 2

In the file **/config/head-config.common.js**, Add to the **link** array:

```
    /** <link> tags for a fonts **/
    { rel: 'stylesheet', href: 'https://fonts.googleapis.com/icon?family=Material+Icons' }
```
- Step 3

In the app Module **/src/app/app.module.ts** or in the Module where material will work add: 

```javascript
// Material 2
import { MaterialModule } from '@angular/material';
import 'hammerjs';
```

```javascript
  imports: [ 
    MaterialModule.forRoot()
  ],
```

Resources: 

1) https://github.com/angular/material2

2) [Code examples](https://github.com/angular/material2/tree/master/src/demo-app)


## b) Add sass support  (Note: the last versión already have support for sass, so you can skip the Step 1, 2. And for the step 4 add that sass code to styles/styles.scss main file.)

- Step 1

`npm install --save-dev  node-sass sass-loader`

- Step 2

In the file **/config/webpack.common.js**, Add to return object of Webpack configuration function, to **module.rules** array

```
        /*
         * To support for *.scss files
         *
         */         
        {
          test: /\.scss$/,
          exclude: /node_modules/,
          loaders: ['raw-loader', 'sass-loader']
        }         
```

- Step 3 

Replace in the component decorator declaration the **.css** files for **.scss**

**Before:**
``` 
  styleUrls: [
    './app.component.css'
  ]
```
  
**After:**
```
  styleUrls: [
    './app.component.scss'
  ]
```

- Step 4 

Create the file **app.component.scss** file add the next code:

 
```sass
@import '~@angular/material/core/theming/all-theme';

// NOTE: Theming is currently experimental and not yet publically released!

@import '~@angular/material/core/theming/all-theme';

// NOTE: Theming is currently experimental and not yet publically released!

@include mat-core();

$primary: mat-palette($mat-deep-purple);
$accent:  mat-palette($mat-amber, A200, A100, A400);

$theme: mat-light-theme($primary, $accent);

@include angular-material-theme($theme);

.m2app-dark {
  $dark-primary: mat-palette($mat-pink, 700, 500, 900);
  $dark-accent:  mat-palette($mat-blue-grey, A200, A100, A400);
  $dark-warn:    mat-palette($mat-deep-orange);

  $dark-theme: mat-dark-theme($dark-primary, $dark-accent, $dark-warn);

  @include angular-material-theme($dark-theme);
}

body {
  font-family: Roboto, 'Helvetica Neue', sans-serif;

  // Helps fonts on OSX looks more consistent with other systems
  // Isn't currently in button styles due to performance concerns
  * {
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  mat-sidenav {
    min-width: 15%;

    [mat-button] {
      width: 100%;
      position: relative;
      bottom: 0;
      margin: 24px 0;
    }
  }

  .demo-content {
    padding: 32px;
  }

  mat-toolbar {
    mat-icon {
      cursor: pointer;
    }

    .demo-toolbar {
      display: flex;
      justify-content: space-between;
      width: 100%;
    }
  }

  h1 {
    font-size: 20px;
  }
}
```

Ref:

1) https://github.com/AngularClass/angular2-webpack-starter/wiki/How-to-include-SCSS-in-components


## c) Restart the server 

Restart the server `npm start`