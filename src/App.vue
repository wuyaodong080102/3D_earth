<template>
  <div id="app">
    <HolographicEarth />
  </div>
</template>

<script>
import HolographicEarth from './components/HolographicEarth.vue'

export default {
  name: 'App',
  components: {
    HolographicEarth
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  overflow-x: hidden;
  background: #000;
}

#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: white;
  min-height: 100vh;
  background: radial-gradient(ellipse at center, #0a0a2a 0%, #000000 100%);
}
</style>
