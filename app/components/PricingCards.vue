<template>
  <ul class="grid gap-4 lg:grid-cols-[1fr_1.12fr_1fr] lg:gap-6">
    <li
      v-for="offre in offres"
      :key="offre.nom"
      class="flex flex-col gap-4 rounded-carte p-6 lg:rounded-[20px] lg:p-7"
      :class="
        offre.recommandee
          ? 'border-4 border-bouton bg-fond shadow-xl lg:border-0 lg:bg-bouton lg:py-9 lg:text-white lg:shadow-bouton/35'
          : 'border-2 border-[#E5E0DD] bg-white lg:my-7'
      "
    >
      <p
        v-if="offre.recommandee"
        class="self-start rounded-full bg-bouton px-3 py-1 text-sm font-bold text-white lg:bg-white lg:text-lien"
      >
        ★ Recommandé
      </p>
      <p
        v-if="offre.type"
        class="text-[13px] font-bold uppercase tracking-wide"
      >
        {{ offre.type }}
      </p>
      <h3 class="text-[22px] font-bold">{{ offre.nom }}</h3>
      <p
        class="text-3xl font-extrabold leading-none text-lien lg:text-[40px]"
        :class="{ 'lg:text-5xl lg:text-white': offre.recommandee }"
      >
        <span v-if="offre.prefixe" class="text-lg">{{ offre.prefixe }}</span>
        {{ offre.prix }}
      </p>
      <p>{{ offre.description }}</p>
      <ul class="flex flex-col gap-2">
        <li v-for="point in offre.points" :key="point" class="flex gap-2">
          <span
            aria-hidden="true"
            class="font-extrabold text-bouton"
            :class="{ 'lg:text-white': offre.recommandee }"
            >✓</span
          >
          <span>{{ point }}</span>
        </li>
      </ul>
      <NuxtLink
        :to="lien"
        external
        target="_blank"
        class="mt-auto hidden rounded-full border-2 px-4 py-3.5 text-center font-bold text-lien lg:block"
        :class="offre.recommandee ? 'border-white bg-white' : 'border-bouton'"
      >
        Choisir {{ offre.nom }}
      </NuxtLink>
    </li>
  </ul>
</template>

<script setup>
defineProps({
  offres: { type: Array, required: true },
  lien: { type: String, required: true },
});
</script>
