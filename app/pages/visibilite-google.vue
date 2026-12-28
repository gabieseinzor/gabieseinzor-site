<template>
  <div>
    <!-- Haut de page -->
    <section class="bg-fond">
      <div class="mx-auto grid max-w-6xl items-center gap-12 px-5 py-10 lg:grid-cols-[1fr_480px] lg:px-10 lg:py-14">
        <div class="flex flex-col items-start gap-5">
          <NuxtLink to="/#services" class="font-bold text-lien">← Tous les services</NuxtLink>
          <h1 class="text-[2rem] font-extrabold leading-tight lg:text-[52px]">
            Être trouvé sur <span class="text-accent">Google</span> à Pamiers et en Ariège
          </h1>
          <p class="lg:text-lg">
            Artisans, commerçants, indépendants : je fais de votre fiche Google une vitrine
            attirante, complète et bien référencée, qui donne envie de vous contacter.
          </p>
          <NuxtLink :to="calendly" external target="_blank" :class="bouton">Réserver un appel gratuit</NuxtLink>
        </div>
        <FicheAvantApres class="hidden lg:block" />
      </div>
    </section>

    <!-- Pour qui -->
    <section :class="bloc">
      <h2 :class="titre">C’est pour vous si…</h2>
      <ul class="grid gap-3 lg:grid-cols-4 lg:gap-5">
        <li
          v-for="signe in signes"
          :key="signe.texte"
          class="flex gap-3 lg:flex-col lg:gap-4 lg:rounded-carte lg:border-2 lg:border-[#E5E0DD] lg:p-6"
        >
          <span aria-hidden="true" class="font-extrabold text-bouton lg:hidden">✓</span>
          <span aria-hidden="true" class="hidden size-13 items-center justify-center rounded-full bg-peche text-2xl lg:flex">
            {{ signe.icone }}
          </span>
          <p class="lg:font-semibold">{{ signe.texte }}</p>
        </li>
      </ul>
    </section>

    <!-- Formules et diagnostic -->
    <section class="bg-fond">
      <div :class="bloc" class="flex flex-col">
        <h2 :class="titre">Mes formules pour votre fiche Google</h2>
        <PricingCards :offres="offres" :lien="calendly" />
        <p class="mt-8 text-gris">
          En option : je mets à jour vos autres fiches (Bing, PagesJaunes, Facebook), 60 € par fiche.
        </p>

        <!-- Sur mobile, le diagnostic passe avant les formules -->
        <div class="order-first mb-10 flex flex-col gap-3 rounded-carte border-2 border-dashed border-bouton bg-white p-6 lg:order-0 lg:mt-10 lg:mb-0 lg:flex-row lg:items-center lg:gap-8 lg:px-8">
          <h3 class="text-[26px] font-bold leading-snug lg:hidden">Commencez par un diagnostic</h3>
          <p class="text-3xl font-extrabold text-lien lg:text-[44px]">59 €</p>
          <div class="flex-1">
            <h3 class="hidden text-xl font-bold lg:block">Pas encore prêt ? Commencez par un diagnostic</h3>
            <p>
              Je regarde ce qu’on trouve sur vous et je vous dis quoi corriger en premier.
              Déduit si vous prenez une formule dans les 30 jours.
            </p>
          </div>
          <NuxtLink :to="calendly" external target="_blank" :class="bouton">Réserver</NuxtLink>
        </div>
      </div>
    </section>

    <div class="flex flex-col">
      <!-- Étapes -->
      <section class="order-2 w-full lg:order-1" :class="bloc">
        <h2 :class="titre">Comment ça se passe</h2>
        <ol class="grid gap-5 lg:grid-cols-3 lg:gap-8">
          <li
            v-for="(etape, i) in etapes"
            :key="etape.titre"
            class="flex gap-4 lg:flex-col lg:gap-3 lg:border-t-4 lg:pt-5"
            :class="etape.couleur"
          >
            <span class="flex size-9 shrink-0 items-center justify-center rounded-full bg-peche font-extrabold text-lien lg:size-auto lg:justify-start lg:bg-transparent lg:text-[56px] lg:leading-none lg:text-accent">
              {{ i + 1 }}
            </span>
            <div>
              <h3 class="font-bold lg:mb-1 lg:text-xl">{{ etape.titre }}</h3>
              <p class="lg:text-gris">{{ etape.texte }}</p>
            </div>
          </li>
        </ol>
      </section>

      <!-- IA et accompagnement -->
      <section class="order-1 bg-fond lg:order-2 lg:bg-texte">
        <div :class="bloc" class="grid gap-10 lg:grid-cols-[1.3fr_1fr] lg:items-center lg:gap-14">
          <div class="flex flex-col gap-4 lg:text-white">
            <h2 class="text-[26px] font-bold leading-snug lg:text-4xl lg:font-extrabold">
              Visible sur Google, <span class="lg:text-[#FF8A5C]">lisible par les IA</span>
            </h2>
            <p class="lg:text-lg">
              Vos clients cherchent sur Google, et de plus en plus avec des assistants comme ChatGPT.
              Ces outils s’appuient sur les informations publiées en ligne sur votre entreprise.
            </p>
            <p class="lg:text-lg">
              Je rends celles de votre fiche Google claires et à jour, et je vous donne les textes
              pour garder les mêmes partout.
            </p>
            <p class="text-sm text-gris lg:text-[#C9C4C1]">
              Aucune position ni recommandation par une IA ne peut être garantie.
            </p>
          </div>
          <div class="flex flex-col gap-4 rounded-carte bg-white p-6 lg:bg-fond lg:p-8">
            <h3 class="text-2xl font-bold leading-snug">Gardez la main sur votre présence Google</h3>
            <p>
              Je vous accompagne ou vous forme : utiliser votre fiche, choisir les bons outils et
              définir une stratégie simple.
            </p>
            <p class="font-bold text-lien">Sur devis</p>
          </div>
        </div>
      </section>
    </div>

    <!-- Questions -->
    <section :class="bloc">
      <div class="grid gap-2 lg:grid-cols-[1fr_2fr] lg:gap-14">
        <h2 :class="titre">Vos questions sur la fiche Google</h2>
        <div class="flex flex-col gap-3">
          <details v-for="item in faq" :key="item.q" class="rounded-carte bg-fond px-5 py-4">
            <summary class="cursor-pointer font-bold">{{ item.q }}</summary>
            <p class="mt-2">{{ item.r }}</p>
          </details>
        </div>
      </div>
    </section>

    <!-- Appel final -->
    <section class="mx-auto max-w-6xl lg:px-10 lg:pb-20">
      <div class="flex flex-col items-start gap-5 bg-fond px-5 py-10 lg:flex-row lg:items-center lg:justify-between lg:rounded-3xl lg:bg-bouton lg:px-14 lg:py-12 lg:text-white">
        <div>
          <h2 class="text-[26px] font-bold leading-snug lg:text-4xl lg:font-extrabold">On en parle ?</h2>
          <p class="lg:text-lg">30 minutes, gratuit et sans engagement.</p>
        </div>
        <NuxtLink :to="calendly" external target="_blank" class="w-full rounded-full bg-bouton px-8 py-4 text-center font-bold text-white sm:w-auto lg:bg-white lg:text-lien">
          Réserver un appel gratuit
        </NuxtLink>
      </div>
    </section>
  </div>
</template>

<script setup>
useSeoMeta({
  title: 'Fiche Google à Pamiers et en Ariège | Gabie Seinzor',
  description:
    'J’optimise votre fiche Google à Pamiers et en Ariège : une vitrine complète et attirante pour les artisans et commerçants. Formules dès 197 €.'
})

const calendly = 'https://calendly.com/gabieseinzor/30min'
const bloc = 'mx-auto max-w-6xl px-5 py-10 lg:px-10 lg:py-20'
const titre = 'mb-5 text-[26px] font-bold leading-snug lg:mb-8 lg:text-4xl lg:font-extrabold'
const bouton = 'w-full rounded-full bg-bouton px-8 py-4 text-center font-bold text-white sm:w-auto'

const signes = [
  { icone: '🏷️', texte: 'Votre fiche est remplie, mais elle ne met pas votre activité en valeur' },
  { icone: '🔍', texte: 'On vous trouve difficilement quand on cherche votre métier' },
  { icone: '📷', texte: 'Votre fiche est vide, incomplète ou sans photos' },
  { icone: '⚠️', texte: 'Vos informations sont fausses ou Google refuse vos modifications' }
]

const offres = [
  {
    nom: 'Essentiel',
    prix: '197 €',
    description: 'Les bonnes informations sur Google.',
    points: ['Fiche Google créée ou corrigée', 'Horaires, zone et contact', 'Services et photos']
  },
  {
    nom: 'Visibilité',
    prix: '347 €',
    recommandee: true,
    description: 'Une vitrine attirante, complète et travaillée pour le référencement.',
    points: [
      'Tout l’Essentiel',
      'Description et services rédigés',
      'Textes et photos prêts à recopier sur vos autres pages',
      'Lien et QR code pour les avis',
      '30 minutes de prise en main'
    ]
  },
  {
    nom: 'Suivi',
    prix: '497 €',
    description: 'On continue ensemble pendant 3 mois.',
    points: [
      'Toute la formule Visibilité',
      'Une publication par mois',
      'Aide pour répondre aux avis',
      'Bilan à 3 mois : vues, appels, itinéraires et conseils'
    ]
  }
]

const etapes = [
  { couleur: 'lg:border-peche', titre: 'On fait le point', texte: 'Un appel de 30 minutes sur votre activité.' },
  { couleur: 'lg:border-[#E89A78]', titre: 'Je complète votre fiche', texte: 'Avec vos informations et vos photos.' },
  { couleur: 'lg:border-bouton', titre: 'Je vous montre', texte: 'Pour la garder à jour vous-même.' }
]

const faq = [
  {
    q: 'C’est quoi le référencement local ?',
    r: 'C’est ce qui aide votre entreprise à apparaître quand on cherche votre métier près de chez vous, sur Google et Google Maps.'
  },
  { q: 'Faut-il avoir un site internet ?', r: 'Non. Une fiche Google peut exister sans site.' },
  { q: 'Serai-je en première position ?', r: 'Personne ne peut le garantir. On rend votre fiche claire et complète.' }
]
</script>
