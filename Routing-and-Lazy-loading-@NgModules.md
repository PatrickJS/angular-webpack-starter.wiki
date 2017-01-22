Routing is supported using the official `@angular/router` module.

## Route definition structure
In an angular application `@NgModule`s is where we define routes. We use the `RouterModule` as a _route definition factory_.  

The root route definition is set on the [app.routes.ts](https://github.com/AngularClass/angular2-webpack-starter/blob/master/src/app/app.routes.ts) module.  

It is the root of the route definition tree.

> If you are not familiar with the basics of routing in an angular application we recommend reading the [official documentation](https://angular.io) and follow the [routing tutorial](https://angular.io/docs/ts/latest/tutorial/toh-pt5.html)

```ts
import { Routes } from '@angular/router';
import { HomeComponent } from './home';
import { AboutComponent } from './about';
import { NoContentComponent } from './no-content';


export const ROUTES: Routes = [
  { path: '',      component: HomeComponent },
  { path: 'home',  component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'detail', loadChildren: './+detail#DetailModule'},
  { path: 'barrel', loadChildren: './+barrel#BarrelModule'},
  { path: '**',    component: NoContentComponent },
];
```

This example shows a simple root route definition that include 2 **lazy loaded** `@NgModule`s using the `loadChildren` property which is part of the `@angular/router` API.

You can also apply `children` and point to an object with children `Routes`
```ts
import { Routes } from '@angular/router';
import { HomeComponent } from './home';
import { childRoutes } from './childRoutes';

export const ROUTES: Routes = [
  { path: '',      component: HomeComponent },
  { path: 'home',  component: HomeComponent },
  { path: 'my-children', children: childRoutes }, // childRoutes: Routes
  { path: '**',    component: NoContentComponent },
];
```

As a general rule of thumb it is recommended to define child routes in `@NgModules` via `loadChildren` and not using `children`. 

The benefits of using `@NgModule` are:  
  - Readable structure.  
  - Logical separation.
  - Easy migration to lazy loading  

When both sync, there is no performance cost between `children` and `loadChildren`.

Remember, it is a recommendation not a rule so common sense most apply. In any case, reverting from one scenario to the other is straight forward.

## Lazy loading
First, let's understand what does it mean to lazy load a `@NgModule`.

The term `lazy loaded` is not a guarantee for asynchrony nor for bundle splitting. Lazy loading in the `@angular/router` means **register the module in the angular application only when the route hits!** 

To lazy load a module we point to it using a path that webpack can resolve into a module, we also add the name of the `@NgModule` class that is exported from that module.

We can use any path that weebpack knows how to resolve, this is the same path we use with **import** statements.  
```
import {  } from 'my-package';
import {  } from '../../path/to/module';
```

In the example above `my-package` and `../../path/to/module` are valid paths that we can use in `loadChildren` as well plus adding `#ModuleName` at the end.

`ng-router-loader` is configured in the loader chain for `*.ts` files.  
The configuration is set so all `loadChildren` strings are converted into separate bundles.  
You can configure it to load modules synchronously which also means no bundle splitting.

For more information about the `ng-router-loader` [click here](https://shlomiassaf.github.io/ng-router-loader/index.html)


## More about lazy loading (optional)
Asynchrony or bundle splitting is not the responsibility of `@angular/router`, it is and implementation detail.  
We achieved it by implementing it in the `loadChildren` expression which can be a literal string or a function.

`@angulr/core` comes with it's on runtime loader for `@NgModule`s, it is an async loader that expects a file on the server.  

Webpack doesn't work this way, it must process all files. By using `ng-router-loader` we tell webpack to replace literal string expressions defined in `loadChildren` with code that defines a new bundle for that `@NgModule` and loads it when invoked.

The literal string is used by `ng-router-loader` to locate the exact path of the file that the `@NgModule` code is in.  
When doing AOT compilation `ng-router-loader` will also manage path resolution between the compiled directory and the source directory.

