### Application _extends_ LaravelMicro (Container)

The container is the heart of the application and has many useful methods for interacting with services and bindings.

```
/**
* Bootstrap the application
*/
import ErrorHandler from "./MyErrorHandler"
import Application from "./Application"
import Providers from "./ServiceProviders"

const app = new Application
app.errorHandler(Handler)

Providers.forEach((ServiceProvider)=>{
    app.register(ServiceProvider)
})

app.boot()
app.start()
```
