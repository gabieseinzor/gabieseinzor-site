<template>
  <header class="px-5 py-4 lg:px-20 lg:py-6" @keydown.esc="fermer">
    <div class="flex items-center justify-between gap-4">
      <NuxtLink to="/" @click="fermer">
        <img
          src="/logo.png"
          alt="Gabie Seinzor, accueil"
          width="429"
          height="164"
          class="h-10 w-auto lg:h-14"
        />
      </NuxtLink>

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

      <!-- Menu ordinateur -->
      <nav
        class="hidden items-center gap-8 text-[0.9375rem] font-semibold lg:flex"
        aria-label="Principale"
      >
        <div class="relative" @focusout="quitterServices">
          <button
            type="button"
            class="cursor-pointer hover:text-lien"
            :aria-expanded="servicesOuvert"
            aria-controls="sous-menu"
            @click="servicesOuvert = !servicesOuvert"
          >
            Services <span aria-hidden="true">▾</span>
          </button>
          <ul
            v-show="servicesOuvert"
            id="sous-menu"
            class="absolute top-full left-0 z-10 mt-3 w-64 rounded-carte bg-white p-2 shadow-xl"
          >
            <li v-for="service in services" :key="service.href">
              <NuxtLink
                :to="service.href"
                class="block rounded-[10px] px-3 py-2 hover:bg-fond hover:text-lien"
                @click="fermer"
              >
                {{ service.nom }}
              </NuxtLink>
            </li>
          </ul>
        </div>

        <NuxtLink
          v-for="lien in liens"
          :key="lien.href"
          :to="lien.href"
          class="hover:text-lien"
        >
          {{ lien.nom }}
        </NuxtLink>

        <NuxtLink
          :to="calendly"
          external
          target="_blank"
          class="rounded-bouton bg-bouton px-6 py-3 font-bold text-white hover:bg-lien"
        >
          Réserver un appel
        </NuxtLink>
      </nav>
    </div>

    <!-- Menu mobile -->
    <nav
      v-show="ouvert"
      id="menu"
      class="mt-4 flex flex-col gap-1 font-semibold lg:hidden"
      aria-label="Mobile"
    >
      <p class="py-2 text-sm text-gris">Services</p>
      <NuxtLink
        v-for="service in services"
        :key="service.href"
        :to="service.href"
        class="py-3 pl-4"
        @click="fermer"
      >
        {{ service.nom }}
      </NuxtLink>

      <NuxtLink
        v-for="lien in liens"
        :key="lien.href"
        :to="lien.href"
        class="py-3"
        @click="fermer"
      >
        {{ lien.nom }}
      </NuxtLink>

      <NuxtLink
        :to="calendly"
        external
        target="_blank"
        class="rounded-bouton bg-bouton px-5 py-3 text-center font-bold text-white"
      >
        Réserver un appel
      </NuxtLink>
    </nav>
  </header>
</template>

<script setup>
const ouvert = ref(false);
const servicesOuvert = ref(false);
const calendly = "https://calendly.com/gabieseinzor/30min";

const services = [
  { nom: 'Tous les services', href: '/#services' },
  { nom: 'Être trouvé sur Google', href: '/visibilite-google' },
  { nom: 'Avoir son site internet', href: '/site-internet' }
]

const liens = [
  { nom: "Offres", href: "/#offres" },
  { nom: "À propos", href: "/#apropos" },
  { nom: "Contact", href: "/#contact" },
];

function fermer() {
  ouvert.value = false;
  servicesOuvert.value = false;
}

// Ferme le sous-menu quand on en sort (clic ailleurs ou touche Tab)
function quitterServices(event) {
  if (!event.currentTarget.contains(event.relatedTarget)) {
    servicesOuvert.value = false;
  }
}
</script>
