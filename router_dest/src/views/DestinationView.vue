<script>
import dataDestinations from '@/data.json'

export default {
  name: "DestinationView",
  data() {
    return {
      destinations: dataDestinations.destinations,
    }
  },
  computed: {
    destination() {
      const slug = this.$route.params.slug
      return this.destinations.find(dest => dest.slug === slug) || null
    }
  },
}
</script>
<template>
  <div v-if="destination" class="destination">
    <button @click="$router.back()">GO BACK</button>
    <h1>{{ destination.name }}</h1>
    <img :src="'/images/' + destination.image" :alt="destination.name">
    <p class="description">{{ destination.description }}</p>
    <div class="experiences">
      <h2>Experiences in {{ destination.name }}</h2>
      <div class="experience-list">
        <div v-for="experience in destination.experiences" :key="experience.slug" class="experience-item">
          <router-link :to="{ name: 'Experience', params: { slug: destination.slug, experienceSlug: experience.slug } }">
          <img
                :src="'/images/' + experience.image"
                :alt="experience.name"
                class="experience-thumb"
            >
            <h3>{{ experience.name }}</h3>
          </router-link>
        </div>
      </div>
    </div>
    <router-view></router-view>
  </div>
  
  <div v-else class="not-found">
    <p>Destination not found.</p>
    <button @click="$router.push('/')">Go home</button>
  </div>

</template>
<style scoped>
.experience-list {
  display: flex;
  gap: 15px;
}
</style>