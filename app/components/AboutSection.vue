<template>
  <section
    id="apropos"
    class="mx-auto grid max-w-6xl gap-6 px-5 py-12 lg:grid-cols-[1fr_1.3fr] lg:gap-16 lg:px-20 lg:py-24"
  >
    <img
      src="/gabie-seinzor-accompagnement-numerique-ariege.jpg"
      width="968"
      height="1210"
      alt="Gabrielle Seinzor, accompagnement numérique en Ariège"
      loading="lazy"
      class="h-auto w-full self-start rounded-carte"
    />

    <div class="flex flex-col gap-4">
      <h2 class="text-[1.625rem] font-bold leading-tight lg:text-4xl">
        À propos
      </h2>
      <p class="text-base lg:text-[1.0625rem]">
        Je suis Gabrielle, consultante digitale à Pamiers, en Ariège.
      </p>
      <p class="text-base lg:text-[1.0625rem]">
        Développeuse de formation, passée par le privé, l’associatif et le
        service public, j’ai appris que le meilleur outil numérique est celui
        que vous utilisez vraiment.
      </p>

      <h3 class="mt-4 text-xl font-bold leading-snug lg:text-[1.375rem]">
        Mes repères
      </h3>
      <ul class="flex flex-col gap-3 text-base lg:text-[1.0625rem]">
        <li v-for="repere in reperes" :key="repere" class="flex gap-3">
          <span aria-hidden="true" class="font-extrabold text-bouton">✓</span>
          <span>{{ repere }}</span>
        </li>
      </ul>

      <a
        href="https://calendly.com/gabieseinzor/30min"
        class="mt-4 rounded-bouton bg-bouton px-5 py-3 text-center font-bold text-white hover:bg-lien sm:self-start lg:px-8 lg:py-4"
        >Réserver un appel</a
      >
    </div>
  </section>
</template>

<script setup>
const reperes = [
  "Contributrice sur Google Maps depuis 8 ans : mes photos et avis ont été vus plus de 6 millions de fois",
  "Prix SmartCodeuses 2019",
  "Certifiée en intelligence artificielle, marketing digital et design thinking (Microsoft et NetHope, Google, HubSpot, IBM)",
  "Formée aux outils collaboratifs, à la transformation digitale et au développement web et mobile",
  "En formation de Concepteur Développeur d’Applications (ADRAR, Toulouse)",
];
</script>
