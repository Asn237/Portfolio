<template>
  <section id="home" class="home">
    <h1>Hello, I'm ASONGLEFAC NICCASIUS</h1>
    <h3>Full Stack Developer (Vue.js)</h3>

    <p>
  I build clean, responsive and user-friendly web applications.
</p>

<a href="#projects" class="btn">View My Work</a>

  </section>
</template>

<script>
export default {
  name: "HomeSection"
}
</script>

<style scoped>
.home {
  background: linear-gradient(135deg, #2563EB, #38BDF8);
  color: white;
  padding-top: 120px;
  padding-bottom: 120px;
}

.home h1 {
  font-size: 46px;
}

.home h3 {
  font-weight: 400;
  margin-top: 10px;
}

.home p {
  font-size: 18px;
  opacity: 0.9;
}
.btn {
  display: inline-block;
  margin-top: 25px;
  padding: 12px 30px;
  background-color: white;
  color: #2563EB;
  font-weight: bold;
  border-radius: 30px;
  text-decoration: none;
  transition: transform 0.3s, background 0.3s;
}


</style>

