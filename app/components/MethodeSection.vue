<template>
  <section
    id="methode"
    class="flex flex-col gap-6 px-5 py-12 lg:gap-8 lg:px-20 lg:py-16"
  >
    <div class="text-center">
      <h2 class="mb-2 text-[1.625rem] font-bold leading-tight lg:text-4xl">
        Ma méthode
      </h2>
      <p class="text-base lg:text-[1.0625rem]">
        Artisans, commerçants et associations à Pamiers et en Ariège : 4 étapes
        pour être visibles sur Google et
        <strong>choisis par vos clients</strong>
      </p>
    </div>

    <ol
      class="mx-auto grid w-full max-w-6xl gap-4 sm:grid-cols-2 lg:grid-cols-4 lg:gap-6"
    >
      <li
        v-for="(etape, i) in etapes"
        :key="etape.titre"
        class="flex flex-col gap-3 rounded-carte border-t-6 border-accent bg-fond p-5 lg:p-6"
      >
        <div class="flex items-center justify-between" aria-hidden="true">
          <span
            class="flex size-12 items-center justify-center rounded-full bg-white text-bouton lg:size-14"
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
              <path :d="etape.icone" />
            </svg>
          </span>
          <span class="text-3xl font-extrabold text-lien lg:text-4xl">{{
            i + 1
          }}</span>
        </div>
        <h3 class="text-xl font-bold leading-snug lg:text-[1.375rem]">
          {{ etape.titre }}
        </h3>
        <p class="text-base lg:text-[1.0625rem]">{{ etape.texte }}</p>
      </li>
    </ol>

    <a
      href="https://calendly.com/gabieseinzor/30min"
      class="rounded-bouton bg-bouton px-5 py-3 text-center font-bold text-white hover:bg-lien sm:self-center lg:px-8 lg:py-4"
      >Réserver un appel</a
    >
  </section>
</template>

<script setup>
const etapes = [
  {
    titre: "Être trouvé",
    texte: "Vos clients vous trouvent sur Google et Maps.",
    icone:
      "M12 21s-7-6.1-7-11.5a7 7 0 0 1 14 0C19 14.9 12 21 12 21zM12 7a2.5 2.5 0 1 0 0 5a2.5 2.5 0 1 0 0-5z",
  },
  {
    titre: "Être compris",
    texte: "Ils voient vite ce que vous faites, et où.",
    icone: "M4 5h16v11H9l-5 4zM8 9h8M8 12.5h5",
  },
  {
    titre: "Être crédible",
    texte: "Vos vraies photos et vos avis les rassurent.",
    icone: "M12 3a9 9 0 1 0 0 18a9 9 0 1 0 0-18zM8 12.5l3 3 5-6",
  },
  {
    titre: "Être considéré",
    texte: "Le moment venu, c’est vous qu’ils appellent.",
    icone:
      "M12 3l2.7 5.6 6.1.8-4.5 4.2 1.1 6.1L12 16.8l-5.4 2.9 1.1-6.1-4.5-4.2 6.1-.8z",
  },
];
</script>
