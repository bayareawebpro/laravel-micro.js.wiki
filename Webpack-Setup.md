

```
// Laravel Micro Mix Config
mix.options({
	processCssUrls: false,
	uglify: {
		uglifyOptions: {
			mangle: {
				keep_fnames: true,
				reserved: [
				    'App',
				    'MyService',
				]
			},
		}
	},
})

//Enable ES6 Babel Compile for Laravel Micro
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