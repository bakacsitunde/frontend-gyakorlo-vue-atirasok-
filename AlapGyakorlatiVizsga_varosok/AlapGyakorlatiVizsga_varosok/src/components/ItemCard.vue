<script setup>
import { computed } from 'vue'

const props = defineProps({
  item: { type: Object, required: true }
})

const emit = defineEmits(['details'])

// Közvetlen hivatkozások a város adatmezőire
const id = computed(() => props.item.id)
const name = computed(() => props.item.name)
const photo = computed(() => props.item.photo)
</script>

<template>
  <div class="card h-100 shadow-sm">
    <img v-if="photo" :src="photo" :alt="name" class="card-img-top object-fit-cover" style="height: 250px;" />
    <div v-else class="bg-secondary-subtle text-center p-5 text-muted">Nincs kép</div>

    <div class="card-body d-flex flex-column">
  
      <h5 class="card-title mb-1">{{ name }}</h5>
      
      <RouterLink :to="{ name: 'city-details', params: { id: item.id } }" class="btn btn-primary mt-auto w-100" @click="emit('details', id)">
        Részletek
      </RouterLink>
    </div>
  </div>
</template>
