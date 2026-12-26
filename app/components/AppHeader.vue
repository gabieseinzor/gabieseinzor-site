<template>
  <header class="px-5 py-4 lg:px-20 lg:py-6" @keydown.esc="ouvert = false">
    <div class="flex items-center justify-between gap-4">
      <a href="/">
        <img
          src="/logo.png"
          alt="Gabie Seinzor, accueil"
          width="429"
          height="164"
          class="h-10 w-auto lg:h-14"
        />
      </a>

      <button
        type="button"
        class="flex size-12 items-center justify-center rounded-carte bg-fond lg:hidden"
        :aria-expanded="ouvert"
        aria-controls="menu"
        aria-label="Menu"
        @click="ouvert = !ouvert"
      >
        <svg
          aria-hidden="true"
          class="size-6"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
        >
          <path
            :d="ouvert ? 'M6 6l12 12M18 6L6 18' : 'M4 7h16M4 12h16M4 17h16'"
          />
        </svg>
      </button>

      <nav
        class="hidden items-center gap-8 text-[0.9375rem] font-semibold lg:flex"
        aria-label="Principale"
      >
        <a
          v-for="lien in liens"
          :key="lien.href"
          :href="lien.href"
          class="hover:text-lien"
          >{{ lien.nom }}</a
        >
        <a
          href="https://calendly.com/gabieseinzor/30min"
          class="rounded-bouton bg-bouton px-6 py-3 font-bold text-white hover:bg-lien"
          >Réserver un appel</a
        >
      </nav>
    </div>

    <nav
      v-show="ouvert"
      id="menu"
      class="mt-4 flex flex-col gap-1 font-semibold lg:hidden"
      aria-label="Mobile"
    >
      <a
        v-for="lien in liens"
        :key="lien.href"
        :href="lien.href"
        class="py-3"
        @click="ouvert = false"
        >{{ lien.nom }}</a
      >
      <a
        href="https://calendly.com/gabieseinzor/30min"
        class="rounded-bouton bg-bouton px-5 py-3 text-center font-bold text-white"
        >Réserver un appel</a
      >
    </nav>
  </header>
</template>

<script setup>
const ouvert = ref(false);
const liens = [
  { nom: "Services", href: "/#services" },
  { nom: "Offres", href: "/#offres" },
  { nom: "À propos", href: "/#apropos" },
  { nom: "Contact", href: "/#contact" },
];
</script>
