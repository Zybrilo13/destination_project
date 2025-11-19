<script>
import dataDestinations from '../data.json'
export default {
  props: {
    slug: {type: String, required: true,},
    experienceSlug: {type: String, required: true,}
  },
  name: "ExperiencesView",
  data() {
    return {
      destinations: dataDestinations.destinations,
    }
  },
  computed: {
    experience() {
      const destinationSlug = this.slug || this.$route.params.slug
      const experienceSlug = this.experienceSlug || this.$route.params.experienceSlug

      const destination = this.destinations.find(dest => dest.slug === destinationSlug)
      if (destination) {
        return destination.experiences.find(exp => exp.slug === experienceSlug)
      }
      return null
    },
  }
}
</script>


<template>
  <div v-if="experience" class="experience-details">
    <h2>{{ experience.name }}</h2>

    <img :src="'/images/' + experience.image" :alt="experience.name">

    <p>{{ experience.description }}</p>
  </div>
</template>
<style scoped>
</style>