<template>
  <section
    id="offres"
    class="flex flex-col gap-6 px-5 py-12 lg:gap-8 lg:px-20 lg:py-16"
  >
    <h2 class="text-center text-[1.625rem] font-bold leading-tight lg:text-4xl">
      Mes offres
    </h2>

    <ul
      class="mx-auto grid w-full max-w-6xl gap-4 md:auto-rows-fr md:grid-cols-2 lg:gap-6"
    >
      <li
        v-for="offre in offres"
        :key="offre.titre"
        class="flex flex-col gap-3 rounded-carte p-5 lg:p-6"
        :class="
          offre.phare
            ? 'border-4 border-bouton bg-fond shadow-xl'
            : 'border-2 border-[#E5E0DD] bg-white'
        "
      >
        <h3 class="text-xl font-bold leading-snug lg:text-[1.375rem]">
          {{ offre.titre }}
        </h3>
        <p class="text-[1.75rem] font-extrabold text-lien lg:text-3xl">
          {{ offre.prix }}
        </p>
        <p class="text-base lg:text-[1.0625rem]">{{ offre.texte }}</p>
        <p v-if="offre.note" class="text-sm text-gris">{{ offre.note }}</p>
      </li>
    </ul>

    <a
      href="https://calendly.com/gabieseinzor/30min"
      class="rounded-bouton bg-bouton px-5 py-3 text-center font-bold text-white hover:bg-lien sm:self-center lg:px-8 lg:py-4"
      >Réserver un appel gratuit</a
    >
  </section>
</template>

<script setup>
const offres = [
  {
    titre: "Diagnostic Visibilité Locale",
    prix: "59 €",
    texte: "Ce qu’on voit de vous en ligne, et quoi améliorer en premier.",
  },
  {
    titre: "Pack Visibilité Locale",
    prix: "dès 197 €",
    texte: "Votre fiche Google complétée, corrections d’adresse comprises.",
  },
  {
    titre: "Site Business Express",
    prix: "dès 947 € HT",
    texte: "Un site vitrine d’une page pour être trouvé et contacté.",
    note: "10 jours minimum · 4 pages ou plus : sur devis",
    phare: true,
  },
  {
    titre: "Conseil et prise en main des outils",
    prix: "Sur devis",
    texte: "Utiliser des outils numériques et protéger vos comptes.",
  },
];
</script>
