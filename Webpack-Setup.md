Class Constructor names are parsed and read by the container for the dependency injection & service provider functionality. You'll need to configure Webpack / Laravel Mix to avoid mangling function names and add the aliases of the injections to the reserved words list. You can develop without specifying these options but once you compile for production you'll need to add them.

An easy way to deal with this is by logging out the registered bindings using the **`app.bindings`** computed property

```
//Disable Terser/Uglify for constructors and the specified argument names.
mix.options({
    //Laravel Mix 3.0
    uglify: {
        uglifyOptions: {
            mangle: {
                keep_fnames: true,
                reserved: [
                    'App',
                    'Kernel',
                    'MyService',
                ]
            },
        }
    },
    //Laravel Mix 4.0
    terser: {
        terserOptions: {
            mangle: {
                keep_fnames: true,
                reserved: [
                    'App',
                    'Kernel',
                    'MyService',
                ]
            },
        }
    },
})
```
### ES6 Class Extends
The codebase comes un-compiled so you can extend classes. Use the babel config below to enable compiling.
```
//Enable ES6 Babel Compile for LaravelMicro.js Sourcecode.
mix.webpackConfig({
    module: {
        rules: [{
            test: /\.js?$/,
            include: [
                path.resolve(__dirname, "node_modules/laravel-micro.js"), 
            ],
            use: [{
                loader: 'babel-loader',
                options: mix.config.babel()
            }]
        }]
    }
})
```