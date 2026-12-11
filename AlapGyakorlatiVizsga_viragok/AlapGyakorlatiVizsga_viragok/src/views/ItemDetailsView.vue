<script setup>
import { computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { useItemStore } from '../stores/itemStore'

const route = useRoute()
const itemStore = useItemStore()

onMounted(() => {
  if (itemStore.items.length === 0) {
    itemStore.loadItems()
  }
})

const item = computed(() => itemStore.findById(route.params.id))
const formattedPrice = computed(() => {
  if (!item.value) return ''

  const price = item.value.price.toLocaleString('hu-HU').replace(/[\u00a0\u202f]/g, ' ')
  return `${price} Ft`
})
</script>

<template>
  <div v-if="itemStore.loading" class="text-center p-5">
    <div class="spinner-border text-primary" role="status"></div>
    <p class="mt-2">Virág adatainak betöltése...</p>
  </div>

  <div v-else-if="itemStore.error" class="alert alert-danger mt-4" role="alert">
    {{ itemStore.error }}
  </div>

  <section v-else-if="item" class="card card-body mt-4 shadow border-0">
    <div class="row g-4 p-2">
      <div class="col-md-4 text-center">
        <img
          v-if="item.photo"
          :src="item.photo"
          :alt="item.name"
          class="img-fluid rounded shadow-sm w-100"
          style="max-height: 380px; object-fit: contain;"
        />
        <div v-else class="bg-secondary-subtle rounded p-5 text-muted">Nincs fotó</div>
      </div>

      <div class="col-md-8 d-flex flex-column">
        <h1 class="display-6 fw-normal mb-1">{{ item.name }}</h1>
        <p class="text-muted mb-3">
          {{ item.type === 'cut' ? 'Vágott virág' : 'Cserepes növény' }}
        </p>

        <p class="fs-4 fw-bold mb-3">{{ formattedPrice }}</p>

        <p class="mb-3">
          <span v-if="item.stock === 0" class="badge text-bg-danger">Elfogyott</span>
          <span v-else-if="item.stock <= 5" class="badge text-bg-warning">
            Már csak {{ item.stock }} db
          </span>
          <span v-else class="badge text-bg-success">Készleten: {{ item.stock }} db</span>
        </p>

        <div class="mb-3">
          <strong class="me-2">Színek:</strong>
          <template v-if="item.colors?.length">
            <span
              v-for="color in item.colors"
              :key="color"
              class="badge text-bg-secondary me-1"
            >{{ color }}</span>
          </template>
          <span v-else class="text-muted">nincs megadva</span>
        </div>

        <div class="form-check mb-3">
          <input
            id="fragrant"
            class="form-check-input"
            type="checkbox"
            :checked="item.fragrant"
            disabled
          />
          <label class="form-check-label" for="fragrant">Illatos</label>
        </div>

        <h2 class="h5 fw-bold mb-2">Leírás</h2>
        <p class="text-secondary lh-base mb-4">{{ item.description || 'Nincs leírás' }}</p>

        <div class="d-flex flex-wrap gap-2 mt-auto pt-3 border-top border-light-subtle">
          
          <RouterLink to="/flowers" class="btn btn-secondary px-4">
            Vissza a virágokhoz
          </RouterLink>
          <button type="button" class="btn btn-primary px-4" :disabled="item.stock === 0">
            Kosárba
          </button>
        </div>
      </div>
    </div>
  </section>

  <div v-else class="alert alert-warning mt-4 text-center">
    A keresett virág nem található (ID: {{ route.params.id }}).
  </div>
</template>
