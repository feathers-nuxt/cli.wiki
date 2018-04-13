## Transpile and Bundle  


`feather-nuxt` allows you to code in any language of choice that compiles to javascript. In fact, `livescript` is prefered in most cases, but you are free use any language with a webpack loader. See [Configuration Wiki Page](https://github.com/feathers-nuxt/cli/wiki/2-Configuration) for instructions on adding a `webpack-loader` or such customization of the bundler.

To transpile to javascript and bundle the entire app invoke the following on your project root

> `npm run f3:build`

If you only want to bundle the client only, then use `npm run f3:build:client` or `npm run f3:build:server` for server code only. 

If the build is successful it should create a `dist` directory on your project root - if one doesn't already exist - and populate it with compiled code and source maps.

#### Nuxt mode
Although `nuxt` allows bundling in `spa` mode or `universal` mode, `feathers-nuxt` uses `nuxt` in `universal` mode only. `feathers-nuxt` is therefore not suitable if you need a single page app only without the backing `feathers` server. In such a case `nuxt` on its own is a better option.
