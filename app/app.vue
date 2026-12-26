<script setup lang="ts">
import AboutSection from "./components/AboutSection.vue";
</script>

<template>
  <div class="bg-white text-texte">
    <AppHeader />
    <main>
      <HeroSection />
      <MethodeSection />
      <ServicesSection />
      <OffresSection />
      <AboutSection />
      <ContactSection />
    </main>
    <AppFooter />
    <BackToTop />
  </div>
</template>
