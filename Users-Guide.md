# Users Guide

## 1. install

```
npm install vue-faui-user-fe 

# or

yarn add vue-faui-user-fe
```

## 2. basic usage
Just set <Navbar/> component to your App.vue file as follows:

```
<template>

  <v-app>

    <!-- 1. use component with "titleStr" and "links" property -->
    <Navbar titleStr="Demo App" :links="links" />

  </v-app>

</template>

<script>
// 2. import vuetify-nav
import {Navbar} from 'vuetify-nav'

export default {

  // 3. export component
  components: { Navbar},

  data: () => ({

    // 4. prepare "links" as an array of icon, text, and route sets.
    links: [
      { icon: 'home', text: 'Home', route: '/'},
      { icon: 'face', text: 'Account', route: '/account'},
      { icon: 'shop', text: 'Purchase', route: '/purchase'},
    ]
  }),
};
</script>
```