<template>
  <div>
    <!-- Haut de page -->
    <section class="bg-fond">
      <div
        class="mx-auto grid max-w-6xl items-center gap-10 px-5 py-10 lg:grid-cols-[1.35fr_1fr] lg:gap-12 lg:px-10 lg:py-14"
      >
        <div class="flex flex-col items-start gap-5">
          <NuxtLink to="/#services" class="font-bold text-lien"
            >← Tous les services</NuxtLink
          >
          <p
            class="rounded-full border-2 border-bouton bg-white px-4 py-1.5 text-sm font-bold text-lien"
          >
            Référencé SEO · Optimisé GEO
          </p>
          <h1 class="text-[2rem] font-extrabold leading-tight lg:text-[52px]">
            Avoir votre <br class="hidden lg:block" />
            <span class="whitespace-nowrap text-accent">site vitrine</span> à
            Pamiers et en Ariège
          </h1>
          <p class="lg:text-lg">
            Artisans, commerçants, indépendants, associations : un site vitrine
            en one page ou en multipage, qui dit qui vous êtes, ce que vous
            faites et comment vous joindre.
          </p>
          <NuxtLink
            :to="calendly"
            external
            target="_blank"
            class="w-full rounded-full bg-bouton px-8 py-4 text-center font-bold text-white sm:w-auto"
          >
            Réserver un appel gratuit
          </NuxtLink>
        </div>

        <!-- Exemple de site sur un téléphone -->
        <figure class="justify-self-center">
          <div
            class="w-67.5 overflow-hidden rounded-[36px] border-10 border-texte bg-white shadow-2xl"
          >
            <div
              aria-hidden="true"
              class="flex h-30 items-center justify-center bg-peche text-4xl"
            >
              🥖
            </div>
            <div class="flex flex-col gap-2.5 p-4 text-[13px]">
              <p class="text-lg font-bold">Boulangerie des Halles</p>
              <p class="text-gris">
                Pains au levain et viennoiseries, faits sur place à Pamiers.
              </p>
              <span
                class="rounded-full bg-bouton p-2.5 text-center font-bold text-white"
                >Appeler</span
              >
              <span
                class="rounded-full border-2 border-peche p-2 text-center font-bold text-lien"
                >Itinéraire</span
              >
            </div>
          </div>
          <figcaption class="mt-2 text-center text-sm text-gris">
            Exemple fictif
          </figcaption>
        </figure>
      </div>
    </section>

    <!-- Pour qui -->
    <section class="mx-auto max-w-6xl px-5 py-10 lg:px-10 lg:py-20">
      <h2
        class="mb-5 text-center text-[26px] font-bold leading-snug lg:mb-8 lg:text-4xl lg:font-extrabold"
      >
        C’est pour vous si…
      </h2>
      <ul class="grid gap-4 lg:grid-cols-4 lg:gap-6">
        <li
          v-for="signe in signes"
          :key="signe"
          class="flex gap-3 rounded-carte border-2 border-[#E5E0DD] p-6 font-semibold"
        >
          <span aria-hidden="true" class="font-extrabold text-bouton">✓</span>
          <p>{{ signe }}</p>
        </li>
      </ul>
    </section>
  </div>

  <!-- SEO et GEO -->
  <section class="bg-texte text-white">
    <div class="mx-auto max-w-6xl px-5 py-10 lg:px-10 lg:py-20">
      <h2
        class="mb-5 text-center text-[26px] font-bold leading-snug lg:mb-8 lg:text-4xl lg:font-extrabold"
      >
        Trouvé sur Google,
        <span class="text-[#FF8A5C]">compris par les IA</span>
      </h2>
      <div class="grid gap-4 lg:grid-cols-2 lg:gap-6">
        <div
          v-for="notion in notions"
          :key="notion.titre"
          class="rounded-[20px] bg-fond p-5 text-texte lg:p-8"
        >
          <h3 class="mb-2 text-[22px] font-bold leading-snug">
            {{ notion.titre }}
          </h3>
          <p>
            <em>{{ notion.terme }}</em
            >{{ notion.texte }}
          </p>
        </div>
      </div>
      <p class="mt-6 text-center text-sm text-[#C9C4C1]">
        Aucune position ni recommandation par une IA ne peut être garantie.
      </p>
    </div>
  </section>

  <!-- Modèles clé en main -->
  <section v-if="modelesPrets.length" class="bg-fond">
    <div class="mx-auto max-w-6xl px-5 py-10 lg:px-10 lg:py-20">
      <div class="mb-8 text-center">
        <h2
          class="text-[26px] font-bold leading-snug lg:text-4xl lg:font-extrabold"
        >
          Un site clé en main pour votre métier
        </h2>
        <p class="mt-2 text-gris">
          Choisissez un modèle : je l’adapte avec vos textes et vos photos
        </p>
      </div>

      <ul class="grid gap-4 lg:grid-cols-3 lg:gap-6">
        <li
          v-for="modele in modelesPrets"
          :key="modele.metier"
          class="flex flex-col gap-4 rounded-[20px] border-2 border-[#E5E0DD] bg-white p-5"
        >
          <img
            v-if="modele.image"
            :src="modele.image"
            :alt="`Aperçu du modèle ${modele.metier}`"
            class="aspect-4/3 w-full rounded-carte object-cover object-top"
            loading="lazy"
          />
          <div>
            <h3 class="text-xl font-bold">{{ modele.metier }}</h3>
            <p class="text-gris">{{ modele.texte }}</p>
          </div>
          <NuxtLink
            :to="modele.lien"
            external
            target="_blank"
            class="mt-auto rounded-full border-2 border-bouton px-5 py-3 text-center font-bold text-lien"
          >
            Voir le modèle
          </NuxtLink>
        </li>
      </ul>

      <p class="mt-8 text-center text-xl">
        <strong>Votre métier n’est pas là ?</strong>
        Imaginons ensemble le site qui vous amènera des clients.
      </p>
    </div>
  </section>
  <!-- Formules -->
  <section class="mx-auto max-w-6xl px-5 py-10 lg:px-10 lg:py-20">
    <div class="mb-8 text-center">
      <h2
        class="text-[26px] font-bold leading-snug lg:text-4xl lg:font-extrabold"
      >
        Mes formules de site vitrine
      </h2>
      <p class="mt-2 text-gris">
        One page ou multipage · 10 jours minimum, délai confirmé au devis
      </p>
    </div>

    <PricingCards :offres="offres" :lien="calendly" />

    <div
      class="mt-8 flex flex-col gap-4 rounded-[20px] border-2 border-dashed border-bouton p-6 lg:flex-row lg:items-center lg:px-8"
    >
      <p class="flex-1">
        <strong class="block text-xl">Un projet plus grand ?</strong>
        Plus de 4 pages, un blog, des réservations ou une boutique : je vous
        fais un devis.
      </p>
      <NuxtLink
        :to="calendly"
        external
        target="_blank"
        class="rounded-full bg-bouton px-8 py-4 text-center font-bold text-white"
      >
        Demander un devis
      </NuxtLink>
    </div>

    <div class="mt-6 grid gap-4 lg:grid-cols-2 lg:gap-6">
      <div class="rounded-carte bg-fond p-6">
        <h3 class="mb-2 text-lg font-bold">Vous fournissez</h3>
        <p>
          Vos textes, vos photos, votre logo et les informations sur votre
          activité.
        </p>
      </div>
      <div class="rounded-carte bg-fond p-6">
        <h3 class="mb-2 text-lg font-bold">À prévoir en plus</h3>
        <p>L’hébergement et le nom de domaine, non inclus dans mes formules.</p>
      </div>
    </div>
  </section>
  <!-- Étapes -->
  <section class="mx-auto max-w-6xl px-5 py-10 lg:px-10 lg:py-20">
    <h2
      class="mb-5 text-center text-[26px] font-bold leading-snug lg:mb-8 lg:text-4xl lg:font-extrabold"
    >
      Comment ça se passe
    </h2>
    <ol class="grid gap-5 lg:grid-cols-3 lg:gap-8">
      <li
        v-for="(etape, i) in etapes"
        :key="etape.titre"
        class="border-t-4 pt-5"
        :class="etape.couleur"
      >
        <span class="text-5xl font-extrabold leading-none text-accent">{{
          i + 1
        }}</span>
        <h3 class="mt-3 mb-1 text-xl font-bold">{{ etape.titre }}</h3>
        <p class="text-gris">{{ etape.texte }}</p>
      </li>
    </ol>
  </section>

  <!-- Questions -->
  <section class="mx-auto max-w-6xl px-5 py-10 lg:px-10 lg:py-20">
    <h2
      class="mb-5 text-center text-[26px] font-bold leading-snug lg:mb-8 lg:text-4xl lg:font-extrabold"
    >
      Vos questions sur le site vitrine
    </h2>
    <div class="mx-auto flex max-w-3xl flex-col gap-3">
      <details
        v-for="item in faq"
        :key="item.q"
        class="rounded-carte bg-fond px-5 py-4"
      >
        <summary class="cursor-pointer font-bold">{{ item.q }}</summary>
        <p class="mt-2">{{ item.r }}</p>
      </details>
    </div>
  </section>

  <!-- Appel final -->
  <section class="mx-auto max-w-6xl px-5 pb-10 lg:px-10 lg:pb-20">
    <div
      class="flex flex-col gap-5 rounded-3xl bg-bouton p-6 text-white lg:flex-row lg:items-center lg:justify-between lg:px-14 lg:py-12"
    >
      <div>
        <h2
          class="text-[26px] font-bold leading-snug lg:text-4xl lg:font-extrabold"
        >
          On en parle ?
        </h2>
        <p class="lg:text-lg">30 minutes, gratuit et sans engagement.</p>
      </div>
      <NuxtLink
        :to="calendly"
        external
        target="_blank"
        class="rounded-full bg-white px-8 py-4 text-center font-bold text-lien"
      >
        Réserver un appel gratuit
      </NuxtLink>
    </div>
  </section>
</template>

<script setup>
useSeoMeta({
  title: "Site vitrine à Pamiers et en Ariège | Gabie Seinzor",
  description:
    "Création de site vitrine one page ou multipage à Pamiers et en Ariège, référencé SEO et optimisé GEO. Formules dès 947 € HT.",
});

const calendly = "https://calendly.com/gabieseinzor/30min";

const signes = [
  "Vous n’avez pas encore de site pour votre activité",
  "Votre site est ancien ou difficile à lire sur un téléphone",
  "Vos clients vous appellent pour des questions simples",
  "Vous avez seulement une page sur les réseaux sociaux",
];

const notions = [
  {
    titre: "SEO : être trouvé sur Google",
    terme: "Search Engine Optimization",
    texte:
      ", ou référencement naturel : les réglages et les textes qui aident votre site à apparaître dans les résultats des moteurs de recherche.",
  },
  {
    titre: "GEO : être compris par les IA",
    terme: "Generative Engine Optimization",
    texte:
      " : des informations claires et structurées pour que les assistants comme ChatGPT puissent comprendre et reprendre votre activité.",
  },
];

const modeles = [
  {
    metier: "Artisan du bâtiment",
    texte: "Prestations, réalisations et demande de devis.",
    image: "",
    lien: "#",
  },
  {
    metier: "Praticien bien-être",
    texte: "Soins, tarifs et prise de contact.",
    image: "",
    lien: "#",
  },
  {
    metier: "Gîte et chambres d’hôtes",
    texte: "Photos, équipements et contact direct.",
    image: "",
    lien: "#",
  },
];

const modelesPrets = modeles.filter((modele) => modele.lien);

const offres = [
  {
    type: "Site vitrine one page",
    nom: "Essentiel",
    prix: "947 € HT",
    description:
      "Votre activité réunie sur une page claire, ouverte à toute heure.",
    points: [
      "Une page complète, adaptée au téléphone",
      "Mentions légales et confidentialité",
      "Boutons appel, e-mail et itinéraire",
      "Référencement SEO et optimisation GEO",
      "Prise en main incluse",
    ],
  },
  {
    type: "Site vitrine one page",
    nom: "Pro",
    prix: "1 197 € HT",
    recommandee: true,
    description:
      "Vos textes retravaillés, pour parler vraiment de votre métier.",
    points: [
      "Tout l’Essentiel : page complète, SEO, GEO et prise en main",
      "SEO local renforcé sur votre ville et ses alentours",
      "Vos textes mis en valeur pour donner confiance",
      "Un formulaire pour recevoir des demandes à toute heure",
    ],
  },
  {
    type: "Site vitrine multipage",
    nom: "Premium",
    prefixe: "dès",
    prix: "1 397 € HT",
    description:
      "Besoin de quelque chose de spécifique ? Un site sur mesure, avec une page par service.",
    points: [
      "Jusqu’à 4 pages + pages légales",
      "Toute la formule Pro",
      "Connexion avec votre fiche Google",
      "Petites mises à jour pendant 3 mois",
      "Bilan à 3 mois et conseils",
    ],
  },
];

const etapes = [
  {
    couleur: "border-peche",
    titre: "On fait le point",
    texte: "Un appel de 30 minutes sur votre activité.",
  },
  {
    couleur: "border-[#E89A78]",
    titre: "Je prépare votre site",
    texte: "Vous validez le design et les textes.",
  },
  {
    couleur: "border-bouton",
    titre: "Mise en ligne",
    texte: "Je vous montre comment l’utiliser.",
  },
];

const faq = [
  {
    q: "Qu’est-ce qu’un site vitrine ?",
    r: "Un site qui présente votre activité, vos services et vos coordonnées. Il ne vend pas en ligne.",
  },
  {
    q: "One page ou multipage : quelle différence ?",
    r: "Le site one page tient sur une seule page que l’on fait défiler : idéal pour une activité simple à présenter. Le site multipage a plusieurs pages, par exemple une par service : chacune peut être trouvée sur Google pour son sujet.",
  },
  {
    q: "SEO, GEO : quelle différence ?",
    r: "Le SEO aide à vous trouver sur Google. Le GEO aide les assistants IA à comprendre qui vous êtes.",
  },
  {
    q: "L’hébergement est-il inclus ?",
    r: "Non. L’hébergement et le nom de domaine sont à votre charge, en plus de la formule.",
  },
  {
    q: "Combien de temps faut-il ?",
    r: "Au moins 10 jours. Le délai est confirmé au devis.",
  },
  {
    q: "Serai-je en première position sur Google ?",
    r: "Personne ne peut le garantir. Votre site pose des bases claires.",
  },
];
</script>
