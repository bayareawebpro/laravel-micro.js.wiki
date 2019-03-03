### **`app.register(MyServiceProvider)`**

Service Providers declare their provided bindings in the "provides" method.  

Providers which set `this.deferred=true` will not have their boot method called until the first binding is resolved.

```
/**
* All Providers are deferred by default. The "boot" method will not 
* be called until the service is resolved the first time.
* To force the provider to boot when the bootProviders method is 
* called, change "deferred" to "false" in the constructor.
*/

import {ServiceProvider} from "laravel-micro.js"
export default class AppServiceProvider extends ServiceProvider {

	/**
	* Provider Constructor.
	* @param app {Application}
	* @return void
	*/
	constructor(app) {
		super(app)
		this.deferred = true  //true by default
	}

	/**
	* Register any application services.
	* @return void
	*/
	register() {
	
		//shared instance once resolved by default
		this.app.bind('MyService', MyImplementation) 
	}

	/**
	* Boot any application services.
	* @return void
	*/
	boot() {
		const instance = this.app.make('MyService')
		instance.serviceMe()
	}

	/**
	* Declare the aliases for the provided services.
	* Used to boot the provider if the service is deferred.
	* @return {Array}
	*/
	get provides() {
		return ['MyService']
	}
}
```

**Register Service Providers with the container.**

```

const app = new App

app.register(AppServiceProvider)
app.register(AuthServiceProvider)
app.register(VueServiceProvider)
app.register(HttpServiceProvider)
app.register(StoreServiceProvider)
// etc...

// or short and sweet...
import Providers from "./ServiceProviders"
Providers.forEach((provider) => app.register(provider))

/**
* Once all the providers are registered, call the "bootProviders" method:
*/
app.bootProviders()
```

**Boot the Service Providers.**

```
app.bootProviders()
```

**`app.isRegistered(string ProviderName)`**

Determines if a Service Provider is registered:

```
if(!app.isRegistered('NotificationServiceProvider')){
    app.register(AlertServiceProvider)
}
```
