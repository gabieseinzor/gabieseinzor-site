<template>
  <section id="contact" class="bg-fond px-4 py-8 lg:px-20 lg:py-12">
    <div
      class="mx-auto grid max-w-[960px] overflow-hidden rounded-carte bg-white shadow-xl lg:grid-cols-[2fr_3fr]"
    >
      <div class="flex flex-col gap-6 bg-accent p-6 text-white lg:p-8">
        <div>
          <h2
            class="mb-2 text-[1.625rem] font-bold leading-tight lg:text-[2rem]"
          >
            Me contacter
          </h2>
          <p class="text-base">
            Un appel de 30 minutes, gratuit et sans engagement.
          </p>
        </div>

        <ul class="flex flex-col gap-4">
          <li v-for="c in contacts" :key="c.nom">
            <p class="text-sm">{{ c.nom }}</p>
            <a
              v-if="c.href"
              :href="c.href"
              class="inline-block break-all py-2 font-bold hover:underline focus-visible:outline-white!"
              >{{ c.valeur }}</a
            >
            <p v-else class="py-2 font-bold">{{ c.valeur }}</p>
          </li>
        </ul>

        <a
          href="https://calendly.com/gabieseinzor/30min"
          class="rounded-bouton bg-white px-5 py-3 text-center font-bold text-lien focus-visible:outline-white!"
          >Réserver un appel gratuit</a
        >
      </div>

      <form
        class="grid content-start gap-4 p-6 sm:grid-cols-2 lg:p-8"
        @submit.prevent="envoyer"
      >
        <label class="flex flex-col gap-1 text-[0.9375rem] font-semibold"
          >Votre nom
          <input
            v-model="form.nom"
            type="text"
            autocomplete="name"
            required
            :class="champ"
          />
        </label>
        <label class="flex flex-col gap-1 text-[0.9375rem] font-semibold"
          >Votre adresse e-mail
          <input
            v-model="form.email"
            type="email"
            autocomplete="email"
            required
            :class="champ"
          />
        </label>
        <label
          class="flex flex-col gap-1 text-[0.9375rem] font-semibold sm:col-span-2"
          >Objet de votre message
          <input v-model="form.objet" type="text" required :class="champ" />
        </label>
        <label
          class="flex flex-col gap-1 text-[0.9375rem] font-semibold sm:col-span-2"
          >Comment puis-je vous aider ?
          <textarea
            v-model="form.message"
            rows="4"
            required
            :class="champ"
          ></textarea>
        </label>
        <p class="text-sm text-gris sm:col-span-2">
          Le bouton ouvre votre messagerie : il reste à envoyer l’e-mail.
          <a href="/confidentialite" class="text-lien underline"
            >Politique de confidentialité</a
          >
        </p>
        <button
          type="submit"
          class="rounded-bouton bg-bouton px-8 py-3 font-bold text-white hover:bg-lien sm:col-span-2 sm:justify-self-end"
        >
          Préparer mon e-mail
        </button>
      </form>
    </div>
  </section>
</template>

<script setup>
const champ =
  "min-h-12 w-full rounded-lg border border-[#8A7A73] bg-white px-3 py-2 text-base font-normal";
const form = reactive({ nom: "", email: "", objet: "", message: "" });
const contacts = [
  {
    nom: "E-mail",
    valeur: "contacter@gabieseinzor.fr",
    href: "mailto:contacter@gabieseinzor.fr",
  },
  { nom: "Téléphone", valeur: "07 44 79 37 99", href: "tel:+33744793799" },
  {
    nom: "WhatsApp",
    valeur: "Écrire sur WhatsApp",
    href: "https://wa.me/33744793799",
  },
  { nom: "Adresse", valeur: "09100 Pamiers, Ariège" },
];

function envoyer() {
  const sujet = encodeURIComponent(form.objet);
  const corps = encodeURIComponent(
    `${form.message}\n\n${form.nom}\n${form.email}`,
  );
  window.location.href = `mailto:contacter@gabieseinzor.fr?subject=${sujet}&body=${corps}`;
}
</script>
