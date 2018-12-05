Welcome to the laralite-js wiki!


```
mix.options({
    uglify: {
        uglifyOptions: {
            mangle: {
                keep_fnames: true,
                reserved: [
                    'App',
                    'Config',
                    'Kernel',
                    'Request',
                    'Vue',
                    'Events',
                    'VueRoot',
                    'MyService'
                ]
            },
            compress: {
                drop_console: mix.inProduction(),
            }
        }
    }
})
```