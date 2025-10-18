<script setup>
import { RouterLink, RouterView } from 'vue-router'
import NavBar from './components/NavBar.vue'
import SubNavbar from "./components/SubNavbar.vue"
import FooterItem from "./components/FooterItem.vue"
import FooterNav from "./components/FooterNav.vue"
</script>

<template>
 <nav-bar/>
 <sub-navbar/>

  <RouterView />
  <footer-item/>
  <footer-nav/>
  
</template>

<style scoped>

</style>
