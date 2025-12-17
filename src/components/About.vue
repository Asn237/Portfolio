<template>
  <section id="about">
    <h2>About Me</h2>
    <p>
      I am a passionate web developer with skills in HTML, CSS,
      JavaScript and Vue.js. I enjoy solving problems and building
      modern web interfaces.
    </p>

    <h3>Skills</h3>
    <ul>
      <li>HTML5</li>
      <li>CSS3</li>
      <li>JavaScript</li>
      <li>Vue.js</li>
      <li>Git & GitHub</li>
    </ul>
  </section>
</template>

<script>
export default {
  name: "AboutSection"
}
</script>
<style scoped>
#about {
  background-color: white;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: inline-block;
  margin: 8px;
  padding: 10px 15px;
  background-color: #E0F2FE;
  color: #0369A1;
  border-radius: 20px;
  font-weight: 500;
}
</style>

