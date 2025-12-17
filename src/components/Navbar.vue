<template>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</template>

<script>
export default {
  name: "AppNavbar"
}
</script>

<style scoped>
nav {
  position: sticky;
  top: 0;
  background-color: #0F172A;
  padding: 15px;
  display: flex;
  justify-content: center;
  gap: 30px;
  z-index: 1000;
}

a {
  color: #E5E7EB;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s;
}


</style>

