<template>
  <article class="mx-auto max-w-3xl px-5 py-10 lg:py-16">
    <h1 class="text-[2rem] font-extrabold leading-tight sm:text-4xl">Mentions légales</h1>

    <h2 class="mt-10 text-[1.625rem] font-bold">Éditeur du site</h2>
    <p class="mt-3">
      Gabrielle Kibouka Seinzor, entrepreneur individuel (EI), micro-entreprise<br>
      Nom commercial : Gabie Seinzor<br>
      Adresse : Impasse des Jardiniers, 09100 Pamiers<br>
      SIREN : 999 365 992<br>
      E-mail : <a href="mailto:contacter@gabieseinzor.fr" class="text-lien underline">contacter@gabieseinzor.fr</a><br>
      Téléphone : <a href="tel:+33744793799" class="text-lien underline">07 44 79 37 99</a>
    </p>

    <h2 class="mt-10 text-[1.625rem] font-bold">Directrice de la publication</h2>
    <p class="mt-3">Gabrielle Kibouka Seinzor</p>

    <h2 class="mt-10 text-[1.625rem] font-bold">Hébergeur</h2>
    <p class="mt-3">
      Ligne Web Services (LWS), SAS<br>
      2 rue Jules Ferry, 88190 Golbey, France<br>
      RCS Épinal 851 993 683<br>
      Téléphone : <a href="tel:+33177623003" class="text-lien underline">01 77 62 30 03</a><br>
      Site : <a href="https://www.lws.fr" class="text-lien underline">www.lws.fr</a>
    </p>

    <h2 class="mt-10 text-[1.625rem] font-bold">Propriété intellectuelle</h2>
    <p class="mt-3">
      Les textes, le logo, les images et la présentation de ce site sont protégés.
      Toute reproduction nécessite une autorisation écrite préalable.
    </p>

    <h2 class="mt-10 text-[1.625rem] font-bold">Données personnelles</h2>
    <p class="mt-3">
      Consultez la
      <NuxtLink to="/confidentialite" class="text-lien underline">politique de confidentialité</NuxtLink>.
    </p>
  </article>
</template>

<script setup>
useSeoMeta({ title: 'Mentions légales | Gabie Seinzor' })
</script>
