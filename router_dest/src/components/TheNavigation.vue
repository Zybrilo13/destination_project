<script setup>
import { useRoute } from 'vue-router'
import data from '@/data.json'

const destinations = data.destinations
const route = useRoute()
</script>

<template>
  <header>
    <nav id="nav" class="nav-bar">
      <router-link class="nav-link" :class="{ active: route.name === 'home' }" to="/">
        Home
      </router-link>

      <div class="destinations-nav">
        <router-link
            v-for="dest in destinations"
            :key="dest.id"
            :to="{ name: 'destination', params: { slug: dest.slug } }"
            class="nav-link"
            :class="{ active: route.params.slug === dest.slug }"
        >
          {{ dest.name }}
        </router-link>
      </div>
    </nav>
  </header>
</template>

<style scoped>
a.nav-link.active {
  color: green !important;
  font-weight: bold;
}
</style>