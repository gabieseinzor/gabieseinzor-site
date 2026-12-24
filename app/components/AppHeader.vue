<template>
  <header
    class="flex flex-wrap items-center justify-between gap-4 px-6 py-4 lg:px-20 lg:py-6"
  >
    <img src="/logo.png" alt="Gabie Seinzor" class="h-11 w-auto lg:h-14" />

    <button
      type="button"
      class="size-12 rounded-carte bg-fond text-2xl lg:hidden"
      aria-label="Menu"
      aria-controls="menu"
      :aria-expanded="ouvert"
      @click="ouvert = !ouvert"
    >
      ☰
    </button>

    <nav
      id="menu"
      :class="ouvert ? 'flex' : 'hidden'"
      class="w-full flex-col gap-4 text-[15px] font-semibold lg:flex lg:w-auto lg:flex-row lg:items-center lg:gap-8"
    >
      <a
        v-for="lien in liens"
        :key="lien.href"
        :href="lien.href"
        class="py-2"
        @click="ouvert = false"
        >{{ lien.nom }}</a
      >
      <a
        href="https://calendly.com/gabieseinzor/30min"
        class="rounded-bouton bg-bouton px-6 py-4 text-center font-bold text-white"
        >Réserver un appel</a
      >
    </nav>
  </header>
</template>

<script setup>
const ouvert = ref(false);
const liens = [
  { nom: "Services", href: "#services" },
  { nom: "Offres", href: "#offres" },
  { nom: "À propos", href: "#apropos" },
  { nom: "Contact", href: "#contact" },
];
</script>
