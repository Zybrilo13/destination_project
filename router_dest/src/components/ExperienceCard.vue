<script setup>
defineProps({
  experience: { type: Object, required: true }
})
</script>

<template>
  <div class="card">
    <h3>{{ experience.name }}</h3>
    <img :src="'/images/' + experience.image" :alt="experience.name" style="width:200px; height:120px; object-fit:cover; border-radius:6px;">
  </div>
</template>

<style scoped>

</style>