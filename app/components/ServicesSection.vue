<template>
  <section
    id="services"
    class="flex flex-col gap-6 px-5 py-12 lg:gap-12 lg:px-20 lg:py-24"
  >
    <div class="text-center">
      <h2 class="mb-2 text-[1.625rem] font-bold leading-tight lg:text-4xl">
        Comment je peux vous aider&nbsp;?
      </h2>
      <p class="text-base text-gris lg:text-[1.0625rem]">
        Services numériques à Pamiers et en Ariège
      </p>
    </div>

    <ul class="mx-auto grid w-full max-w-6xl gap-4 lg:grid-cols-3 lg:gap-6">
      <li
        v-for="service in services"
        :key="service.titre"
        class="relative flex flex-col gap-4 rounded-carte border border-peche bg-fond p-5 lg:p-8"
        :class="{ 'transition-colors hover:border-bouton': service.lien }"
      >
        <span
          aria-hidden="true"
          class="flex size-12 items-center justify-center rounded-full bg-white text-bouton shadow-sm lg:size-14"
        >
          <svg
            class="size-6 lg:size-7"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path :d="service.icone" />
          </svg>
        </span>
        <h3 class="text-xl font-bold leading-snug lg:text-[1.375rem]">
          {{ service.titre }}
        </h3>
        <p class="text-base text-gris lg:text-[1.0625rem]">
          {{ service.texte }}
        </p>
        <NuxtLink
          v-if="service.lien"
          :to="service.lien"
          class="mt-auto font-bold text-lien after:absolute after:inset-0"
        >
          En savoir plus →
        </NuxtLink>
      </li>
    </ul>

    <NuxtLink
      to="https://calendly.com/gabieseinzor/30min"
      target="_blank"
      class="rounded-bouton bg-bouton px-5 py-3 text-center font-bold text-white hover:bg-lien sm:self-center lg:px-8 lg:py-4"
    >
      Réserver un appel gratuit
    </NuxtLink>
  </section>
</template>

<script setup>
const services = [
  {
    titre: "Vous voulez être trouvé\u00a0?",
    texte:
      "Je vérifie ce qu’on voit de vous en ligne et je complète votre fiche Google.",
    icone: "M11 4a7 7 0 1 0 0 14a7 7 0 1 0 0-14zM16 16l4.5 4.5",
    lien: "/visibilite-google",
  },
  {
    titre: "Vous voulez un site internet\u00a0?",
    texte:
      "Je crée votre site vitrine : qui vous êtes, ce que vous faites et comment vous joindre.",
    icone: "M3 5h18v11H3zM8 20h8M12 16v4",
  },
  {
    titre: "Vous voulez être autonome\u00a0?",
    texte:
      "Je vous conseille et vous guide pour utiliser des outils numériques et protéger vos comptes.",
    icone: "M12 3l8 3v6c0 5-3.5 8-8 9c-4.5-1-8-4-8-9V6zM9 12l2 2l4-4",
  },
];
</script>