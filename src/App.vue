<template>
<AppNavbar />
<HomeSection />
<AboutSection />
<ProjectsSection />
<ContactSection />
</template>


<script>
import AppNavbar from './components/Navbar.vue'
import HomeSection from './components/Home.vue'
import AboutSection from './components/About.vue'
import ProjectsSection from './components/Projects.vue'
import ContactSection from './components/Contact.vue'


export default {
components: {
AppNavbar,
HomeSection,
AboutSection,
ProjectsSection,
ContactSection
}
}
</script>