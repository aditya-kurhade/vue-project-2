<template>
  <div class="page">
    <h1>Home Page</h1>

    <p>{{ message }}</p>

    <WelcomeCard title="Vue Router" description="Used for page navigation" />

    <WelcomeCard title="Components" description="Reusable UI blocks" />

  </div>
</template>

<script setup>
import { ref } from 'vue'
import WelcomeCard from '../components/WelcomeCard.vue'

const message = ref('Welcome to Vue website!')

function changeMessage() {
  message.value = 'Vue updated this text!'
}
</script>

<style scoped>
button {
  padding: 10px 15px;
  margin: 20px 0;
  border: none;
  background: #42b883;
  color: #000;
  border-radius: 6px;
  cursor: pointer;
}

.page {
  color: #000;
}
</style>
