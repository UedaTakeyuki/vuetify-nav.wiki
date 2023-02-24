# For Vue2

## By NPM

1. Install vuetify-nav

```
npm install vuetify-nav 

# or

yarn add vuetify-nav 
```

2. Install dependencies
Also, add the following depending packages:
* vuetify@2
* vue-router@3

## By CDN
1. Add CDN links of dependencies to public/index.html. Necessary dependencies are for Vue, Vuetify, vue-router, core-js, and qrcode-of-this-site2.

```
<html lang="">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" href="<%= BASE_URL %>favicon.ico">
    <title><%= htmlWebpackPlugin.options.title %></title>

    <!--vuetify-->
    <link href="https://fonts.googleapis.com/css?family=Roboto:100,300,400,500,700,900" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/@mdi/font@4.x/css/materialdesignicons.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
    <link href="https://cdn.jsdelivr.net/npm/vuetify@2.x/dist/vuetify.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/vue@2.x/dist/vue.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/vuetify@2.x/dist/vuetify.js"></script>
    <script src="https://unpkg.com/vue-router@3/dist/vue-router.js"></script>

    <!-- core-js-bundle -->
    <script src="https://cdn.jsdelivr.net/npm/core-js-bundle@3.28.0/minified.min.js"></script>

    <!--vuetify-nav-->

    <!-- qrcode-of-this-site2 -->
    <script src="https://cdn.jsdelivr.net/npm/qrcode-of-this-site2@1.0.13/dist/QRcode.umd.js"></script>
  </head>
```

2. Install **vuetify-nav by npm

```
npm install vuetify-nav 

# or

yarn add vuetify-nav 
```

3. Exclude dependencies from webpack
Exclude these by setting **vue.config.js** as follows:
```
module.exports = {
  chainWebpack: (config) => {
    // https://qiita.com/uturned0/items/5fdf2d92548274fe56e3
    // https://rinoguchi.net/2020/05/vue-firebase-reduce-bundle-size.html
    // https://stackoverflow.com/questions/66179210/how-to-externalize-a-lib-with-vue-cli
      config.externals({
        vue: 'Vue',
        vuetify: 'Vuetify',
        'vue-router': 'VueRouter',
        'qrcode-of-this-site2':'QRcode',
      })
  }
}
```

4. Initialize vue-router & vuetify
* An example of [router initialization](https://github.com/UedaTakeyuki/vuetify-nav/blob/Vue2/examples/cdn/src/router/index.js).
* An example of [vuetify initialization](https://github.com/UedaTakeyuki/vuetify-nav/blob/Vue2/examples/cdn/src/plugins/vuetify.js)
* An example of [main.js](https://github.com/UedaTakeyuki/vuetify-nav/blob/Vue2/examples/cdn/src/main.js) to use above initializations.