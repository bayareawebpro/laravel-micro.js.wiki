
## Binding
Bind the classes to container with `false` specified so refresh instances are provided every time.
```
this.app.bind('Request',Request, false)
this.app.bind('Response',Response, false)

this.app.bind('Router', () => {
    const router = new VueRouter(Routes)
    router.beforeEach((to, from, next)  => this.app.dispatch({to, from, next}))
    router.afterEach((to, from)          => this.app.terminate({to, from}))
    return router
})

this.app.bind('VueRoot', (Router, Store) => new Vue({
    store: Store,
    router: Router,
    template: `<router-view/>`
}))
```

## Add Application.js methods (extend container):
```
constructor() {
    super()
    this.errorHandler(ErrorHandler)
    this._stack = [
        AuthenticateSession,
        RedirectIfAuthenticated,
    ]
}

/**
 * Dispatch Route Request through Middleware Stack.
 * @return void
 */
dispatch(routerObj) {

    const request = this.make('Request').capture(routerObj)
    this
        .make('Kernel')
        .setMiddleware(this._stack.slice())
        .handle(request, (result) => {
            if (this.isCallable(result.next)) {
                result.next()
            }
        })
}

/**
 * Dispatch Route Request in Reverse Order through Middleware Stack via Terminate.
 * @return void
 */
terminate(routerObj) {
    const response = this.make('Response').make(routerObj)
    this
        .make('Kernel')
        .setMiddleware(this._stack.slice().reverse())
        .terminate(response, (result) => {
            if (this.isCallable(result.next)) {
                result.next()
            }
        })
}
```

## Request

```
export default class Request{

    /**
     * Constructor
     * @param App
     * @param Store
     * @return void
     */
    constructor(App, Store) {
        this.$app = App
        this.$store = Store
        this.route      = {to: null,from: null, next: null}
        this.attributes = {to: null,from: null, next: null}
    }

    /**
     * Get Current User
     * @returns {*}
     */
    user(){
        return this.$store.getters['account/user'] || false
    }

    /**
     * Capture Router Object
     * @param routerObj
     * @return Request
     */
    capture({to, from, next}){
        this.attributes = {to,from,next}
        this.route      = {to,from,next}
        return this
    }

    /**
     * Get Route Guards
     * @returns {*|Array}
     */
    get guard(){
        const {guard} = this.attributes.to.meta
        return guard || []
    }

    /**
     * Has Guard
     * @param alias
     * @returns {boolean}
     */
    hasGuard(alias){
        return this.guard.includes(alias)
    }

    /**
     * Get Next Route
     * @returns {*|Array}
     */
    get to(){
        return this.attributes.to || false
    }

    /**
     * Get Previous Route
     * @returns {*|Array}
     */
    get from(){
        return this.attributes.from || false
    }

    /**
     * "Next" Callback
     * @return void
     */
    next(){
        this.attributes.next()
    }

    /**
     * Redirect
     * @param path
     * @returns {function(): *}
     */
    redirect(path){
        return this.attributes.next = () => this.route.next(path)
    }

    /**
     * Redirect to Previous Route
     * @return void
     */
    previous(){
        this.redirect(this.from.fullPath)
    }
}

```

## Response
```
export default class Response{

    /**
     * Constructor
     * @param App
     * @param Store
     * @return void
     */
    constructor(App, Store) {
        this.$app = App
        this.$store = Store
        this.attributes = {to: null, from: null}
    }

    /**
     * Make Router Response Object
     * @param routerObj
     * @return Response
     */
    make({to, from}){
        this.attributes = {to,from}
        return this
    }

    /**
     * Get Current Route
     * @returns {*|Array}
     */
    get to(){
        return this.attributes.to || false
    }

    /**
     * Get Previous Route
     * @returns {*|Array}
     */
    get from(){
        return this.attributes.from || false
    }
}

```


## Middleware Usage
```
export default class AuthenticateSession {

	constructor(App) {
	    this.$app = App
	}

	/**
	 * Handle Next.
         * @param request {Object}
         * @param nextPipe function
	 * @return {*}
	 */
	handle(request, nextPipe) {

        if(request.hasGuard('auth') && !request.user()){
            this.$app.log('[Middleware] AuthenticateSession')
            request.redirect(`/auth/authorize?redirect=${request.to.path}`)
        }

        return nextPipe(request)
	}

	/**
	 * Terminate Next.
	 * @param response {Object}
	 * @param nextPipe function
	 * @return {*}
	 */
	terminate(response, nextPipe) {
		return nextPipe(response)
	}
}

```