<template>
  <nav class="navbar">
    <h2>My Vue Site</h2>

    <div class="links">
      <router-link to="/">Home</router-link>
      <router-link to="/about">About</router-link>
      <router-link to="/contact">Contact</router-link>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #42b883;
  color: white;
  padding: 15px 30px;
  flex-wrap: wrap;
  gap: 12px 20px;
}

.links {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}

.router-link-active {
  border-bottom: 2px solid white;
}

@media (max-width: 700px) {
  .navbar {
    flex-direction: column;
    align-items: flex-start;
  }

  .links {
    width: 100%;
    gap: 12px;
  }
}
</style>
