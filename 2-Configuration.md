`feathers-nuxt` uses [backpack](https://github.com/jaredpalmer/backpack) - _a minimalistic build system_ - to handles all the _file-watching_, _live-reloading_, _transpiling_, and _bundling_ of **_server side code_** so you don't have to. `nuxt` takes care of the same for **__client side code__**.

Under the hood, both `nuxt` and `backpack` are [webpack](https://webpack.js.org/) configuration. They only differ in that while `backpack` bundle targets only `server runtime` i.e `node` , `nuxt` bundle primarily targets `client runtime` i.e `browser`. 

Both allow customization using respective `config.js` files i.e `nuxt.config.js` for `nuxt` and `backpack.config.js` for backpack. To simplify customization, however, `feathers-nuxt` allows using a single config file - `fn.config.js` in place of the two which exports an object with two keys - nuxt and backpack - whose values are the same configuration options you would put in the separate config files.

To see respective documentation for options available for customizing `nuxt` and `webpack`.

