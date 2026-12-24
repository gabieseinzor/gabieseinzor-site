<template>
  <section
    id="services"
    class="flex flex-col gap-6 px-5 py-12 lg:gap-8 lg:px-20 lg:py-16"
  >
    <div class="text-center">
      <h2 class="mb-2 text-3xl font-bold leading-tight lg:text-4xl">
        Comment je peux vous aider ?
      </h2>
      <p class="text-[17px]">Services numériques à Pamiers et en Ariège</p>
    </div>

    <ul class="mx-auto flex w-full max-w-240 flex-col gap-4 lg:gap-6">
      <li
        v-for="service in services"
        :key="service.titre"
        class="flex items-center justify-between gap-4 rounded-carte border-t-6 border-accent bg-fond p-6 lg:gap-8 lg:p-8"
      >
        <div>
          <h3 class="mb-2 text-[22px] font-bold leading-snug">
            {{ service.titre }}
          </h3>
          <p class="text-[17px]">{{ service.texte }}</p>
        </div>
        <span
          aria-hidden="true"
          class="flex size-10 shrink-0 items-center justify-center rounded-full bg-white text-xl font-bold text-bouton lg:size-14 lg:text-2xl"
          >✓</span
        >
      </li>
    </ul>

    <a
      href="https://calendly.com/gabieseinzor/30min"
      class="rounded-bouton bg-bouton px-8 py-4 text-center font-bold text-white sm:self-center"
    >
      Réserver un appel gratuit
    </a>
  </section>
</template>

<script setup>
const services = [
  {
    titre: "Vous voulez qu’on vous trouve ?",
    texte:
      "Je vérifie ce qu’on voit de vous en ligne et je complète votre fiche Google.",
  },
  {
    titre: "Vous voulez un site internet ?",
    texte:
      "Je crée votre site vitrine : qui vous êtes, ce que vous faites et comment vous joindre.",
  },
  {
    titre: "Vous voulez être autonome ?",
    texte:
      "Je vous conseille et vous guide pour utiliser des outils numériques et protéger vos comptes.",
  },
];
</script>
