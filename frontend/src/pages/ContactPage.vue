<template>
  <div class="page">
    <h1>Contact Page</h1>

    <input v-model="name" placeholder="Enter your name" />

    <p>Hello {{ name }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
</script>

<style scoped>
input {
  padding: 10px;
  margin: 15px 0;
}

.page {
  color: #000;
}
</style>
