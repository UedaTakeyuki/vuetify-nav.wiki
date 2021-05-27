# Users Guide

## 1. install

```
npm install vuetify-nav 

# or

yarn add vuetify-nav
```

## 2. basic usage
In your ``App.vue`` file, follow the steps below:

1. import vuetify-nav  
Import it with appropriate name like ``Navbar``.

2. export component  
bbb

3. prepare "links" as an array of icon, text, and route sets.  
ccc

4. use component with "titleStr" and "links" property  
ccc

refer to the code below:

```
<template>

  <v-app>

    <!-- 4. use component with "titleStr" and "links" property -->
    <Navbar titleStr="Demo App" :links="links" />

  </v-app>

</template>

<script>
// 1. import vuetify-nav
import {Navbar} from 'vuetify-nav'

export default {

  // 2. export component
  components: { Navbar},

  data: () => ({

    // 3. prepare "links" as an array of icon, text, and route sets.
    links: [
      { icon: 'home', text: 'Home', route: '/'},
      { icon: 'face', text: 'Account', route: '/account'},
      { icon: 'shop', text: 'Purchase', route: '/purchase'},
    ]
  }),
};
</script>
```