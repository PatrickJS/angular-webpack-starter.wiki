`npm install jade-loader`  

```typescript
module.exports = {
  module: {
    loaders: [
      { test: /\.jade$/, loader: 'jade-loader' }
    ]
  }
}
```

```typescript
@Component({
  selector: 'app',
  template: require('./file.jade')
})
```