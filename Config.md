The included ConfigServiceProvider is a simple repository for storing key values in a object tree.  It features environment detection methods as part of it's interface.

It has one required dependency (App) and one optional parameter options (object).  It can be instantiated from the container or you can import and use it manually.

Preview this service in action on the demo app: 

https://bayareawebpro.github.io/laravel-micro.js/#/config

```
import LaravelMicro, {AppServiceProvider, ConfigServiceProvider}  from 'laravel-micro.js'

const app = new LaravelMicro;
app.register(AppServiceProvider)
app.register(ConfigServiceProvider)
app.bootProviders()

const config = container.make('Config')
config.setInstance({
 debug: true
})
```


**config.get(dotSyntax, fallback = null)**
```
let fallback = false
const value = config.get('my.nest.property', fallback)
```



**config.set(dotSyntax, value)**
```
config.set('my.nest.property', [1,2,3,4])
```




**config.all()**
```
const options = config.all()
```


**config.setInstance(object)** (reset the root object)
```
config.setInstance({
 debug: true
})
```



**config.toConfig(dotSyntax)** (cast property to new config instance)
```
config.setInstance({
  services:{
    auth: {
       token: 'XXX'
    }
  }
})

const auth = config.toConfig('services.auth')
const token = auth.get('token')
```

### Environment Detection: (computed properties)

```
const boolVal = config.isTesting
```
(Implementation: process.env.NODE_ENV === 'testing')

```
const boolVal = config.isDevelopment
```
(Implementation: process.env.NODE_ENV === 'development')

```
const boolVal = config.isProduction
```
(Implementation: process.env.NODE_ENV === 'production')