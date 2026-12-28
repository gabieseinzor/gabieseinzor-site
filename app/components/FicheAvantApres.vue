<template>
  <figure>
    <div class="relative h-117.5">
      <div class="absolute top-0 left-0 flex w-62.5 -rotate-4 flex-col gap-2.5 rounded-carte bg-white p-5 text-gris shadow-lg">
        <span class="self-start rounded-full bg-[#EAE7E5] px-3.5 py-1 text-[13px] font-bold">Avant</span>
        <div class="flex h-17.5 items-center justify-center rounded-[10px] border-2 border-dashed border-[#C9C4C1] text-[13px]">
          Aucune photo
        </div>
        <strong class="text-texte">Boulangerie</strong>
        <p class="text-sm">Horaires non renseignés<br>Pas de description<br>Pas de numéro</p>
      </div>

      <div class="absolute top-20 right-0 flex w-85 flex-col gap-3 rounded-carte border-3 border-bouton bg-white p-5 shadow-2xl">
        <span class="self-start rounded-full bg-bouton px-3.5 py-1 text-[13px] font-bold text-white">Après</span>
        <div aria-hidden="true" class="grid grid-cols-3 gap-2 text-3xl">
          <div
            v-for="photo in photos"
            :key="photo.icone"
            class="flex h-20.5 items-center justify-center rounded-[10px]"
            :class="photo.fond"
          >
            {{ photo.icone }}
          </div>
        </div>
        <div>
          <strong class="text-[19px]">Boulangerie des Halles</strong>
          <p class="text-sm text-gris">Pains au levain et viennoiseries, faits sur place.</p>
        </div>
        <p class="text-sm"><strong class="text-[#1E6B35]">Ouvert</strong> · Ferme à 19 h<br>Centre-ville, Pamiers</p>
        <div class="flex gap-2 text-[13px] font-bold text-lien">
          <span v-for="action in actions" :key="action" class="flex-1 rounded-full border-2 border-peche py-2 text-center">
            {{ action }}
          </span>
        </div>
      </div>
    </div>
    <figcaption class="mt-2 text-right text-[13px] text-gris">Exemple fictif</figcaption>
  </figure>
</template>

<script setup>
const photos = [
  { icone: '🥖', fond: 'bg-peche' },
  { icone: '🥐', fond: 'bg-[#FBE9DF]' },
  { icone: '🏪', fond: 'bg-[#EFC9B6]' }
]
const actions = ['Appeler', 'Itinéraire', 'Site web']
</script>
