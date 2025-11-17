<script setup>
import TheNavigation from '@/components/TheNavigation.vue'
</script>

<template>
  <div id="app">
    <TheNavigation />
    <main class="container">
      <router-view />
    </main>
  </div>
</template>

<style scoped>

</style>
