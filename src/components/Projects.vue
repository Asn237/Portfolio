<template>
  <section id="projects">
    <h2>Projects</h2>

    <div class="project">
      <h4>Personal Portfolio</h4>
      <p>A responsive portfolio built with Vue.js and CSS.</p>
    </div>

    <div class="project">
      <h4>REST API</h4>
      <p>Backend API built with Node.js and Express.</p>
    </div>

    <div class="project">
      <h4>Student Management System</h4>
      <p>Web application for managing students and results.</p>
    </div>
  </section>
</template>

<script>
export default {
  name: "ProjectsSection"
}
</script>

<style scoped>
#projects {
  background-color: #F1F5F9;
}

.project {
  background: white;
  border-radius: 12px;
  padding: 20px;
  margin: 20px auto;
  max-width: 520px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s;
}

.project:hover {
  transform: translateY(-5px);
}

.project h4 {
  color: #2563EB;
}
.project p {
  transition: color 0.3s;
}

.project:hover p {
  color: #334155;
}
.project {
  width: 90%;
  max-width: 520px;
}


</style>

