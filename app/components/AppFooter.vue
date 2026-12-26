<template>
  <footer
    class="flex flex-col gap-4 bg-texte px-5 py-8 text-[0.9375rem] text-white lg:flex-row lg:items-center lg:justify-between lg:px-20"
  >
    <p>© {{ annee }} Gabie Seinzor · Pamiers, Ariège</p>
    <nav aria-label="Pied de page" class="flex flex-wrap gap-x-6 gap-y-2">
      <a
        v-for="lien in liens"
        :key="lien.nom"
        :href="lien.href"
        class="py-2 hover:text-peche focus-visible:outline-white!"
        >{{ lien.nom }}</a
      >
    </nav>
  </footer>
</template>

<script setup>
const annee = new Date().getFullYear();
const liens = [
  { nom: "Mentions légales", href: "/mentions-legales" },
  { nom: "Politique de confidentialité", href: "/confidentialite" },
  { nom: "LinkedIn", href: "https://www.linkedin.com/in/gabie-seinzor/" },
];
</script>
