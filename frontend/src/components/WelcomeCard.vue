<template>
  <div class="card">
    <h3>{{ title }}</h3>
    <p>{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  description: String,
})
</script>

<style scoped>
.card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  margin: 10px 0;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
}
</style>
