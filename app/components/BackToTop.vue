<template>
  <button
    v-show="visible"
    type="button"
    aria-label="Remonter en haut de la page"
    @click="remonter"
    class="fixed right-4 bottom-4 z-50 flex size-12 items-center justify-center rounded-full bg-bouton text-white shadow-lg lg:hidden"
  >
    <svg
      aria-hidden="true"
      class="size-6"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2.4"
      stroke-linecap="round"
      stroke-linejoin="round"
    >
      <path d="M12 19V5M6 11l6-6 6 6" />
    </svg>
  </button>
</template>

<script setup>
const visible = ref(false);

function surDefilement() {
  visible.value = window.scrollY > 500;
}

function remonter() {
  window.scrollTo({ top: 0 });
}

onMounted(() => {
  window.addEventListener("scroll", surDefilement, { passive: true });
  surDefilement();
});

onUnmounted(() => window.removeEventListener("scroll", surDefilement));
</script>
