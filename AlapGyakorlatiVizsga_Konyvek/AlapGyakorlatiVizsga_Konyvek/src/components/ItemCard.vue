<script setup>
import { computed } from 'vue'

const props = defineProps({
  item: { type: Object, required: true }
})

const emit = defineEmits(['details'])

// Közvetlen, tiszta hivatkozások a JSON struktúrára
const id = computed(() => props.item.id)
const title = computed(() => props.item.title)
const author = computed(() => props.item.author)
const cover = computed(() => props.item.cover)
</script>

<template>
  <div class="card h-100 shadow-sm">
    <!-- Könyv borítóképe a JSON-ből -->
    <img v-if="cover" :src="cover" :alt="title" class="card-img-top object-fit-cover" style="height: 250px;" />
    <div v-else class="bg-secondary-subtle text-center p-5 text-muted">Nincs borítókép</div>

    <div class="card-body d-flex flex-column">
      <!-- Cím és Szerző -->
      <h5 class="card-title mb-1">{{ title }}</h5>
      <p class="text-muted small mb-3">Szerző: {{ author }}</p>

      <!-- Navigáció a külön részletek lapra; kattintáskor a szülő is értesül -->
      <RouterLink :to="'/items/' + id" class="btn btn-primary mt-auto w-100" @click="emit('details', id)">
        Részletek
      </RouterLink>
    </div>
  </div>
</template>
