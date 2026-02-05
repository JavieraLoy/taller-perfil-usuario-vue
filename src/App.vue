<template>
  <div id="app">
    <PerfilUsuario/>
  </div>
</template>

<script>
import PerfilUsuario from './components/PerfilUsuario.vue';

export default {
  name: 'App',
  components: {
    PerfilUsuario
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
