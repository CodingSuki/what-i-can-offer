<script setup lang="ts">

</script>

<template>
  <div id="app">
    <header>
      <nav>
        <router-link to="/">Home</router-link> |
        <router-link to="/about">About</router-link> |
        <router-link to="/contact">Contact</router-link>
      </nav>
    </header>

    <router-view />
  </div>
</template>

<style scoped>
header {
  padding: 1rem;
  background: #f4f4f4;
}
nav {
  display: flex;
  gap: 1rem;
}
a {
  text-decoration: none;
  color: #333;
}
a.router-link-active {
  font-weight: bold;
}
</style>
