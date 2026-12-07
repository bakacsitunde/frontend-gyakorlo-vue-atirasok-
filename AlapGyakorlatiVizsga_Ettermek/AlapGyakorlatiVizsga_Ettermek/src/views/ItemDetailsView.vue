<script setup>
import { computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { useItemStore } from '../stores/itemStore'

const route = useRoute()
const id = route.params.id

const itemStore = useItemStore()

onMounted(() => {
  if (itemStore.items.length === 0) {
    itemStore.loadItems()
  }
})

const item = computed(() => itemStore.findById(id))

// Értékelés kiszámítása (ha a JSON-ben nincs rating mező, alapértelmezetten 4.5)
const rating = computed(() => item.value?.rating ?? 4.5)

// Az ISBN szám kinyerése a borítókép URL-jéből (opcionális, ha nincs külön ISBN mező a JSON-ben)
const isbn = computed(() => {
  if (!item.value?.photo) return '0061122416'
  const match = item.value.photo.match(/isbn\/([0-9X]+)-M/)
  return match ? match[1] : '0061122416'
})
</script>

<template>
  <div v-if="itemStore.loading" class="text-center p-5">
    <div class="spinner-border text-primary" role="status"></div>
    <p class="mt-2">Étterm adatainak betöltése...</p>
  </div>

  <div v-else-if="itemStore.error" class="alert alert-danger mt-4" role="alert">
    {{ itemStore.error }}
  </div>

  <section v-else-if="item" class="card card-body mt-4 shadow border-0">
    <div class="row g-4 p-2">
      <!-- Bal oldal: Borítókép -->
      <div class="col-md-3 text-center">
        <img v-if="item.photo" :src="item.photo" :alt="item.name" class="img-fluid rounded shadow-sm w-100" style="max-height: 380px; object-fit: contain;" />
      </div>
      
      <!-- Jobb oldal: etterem adatai és Értékelés sáv -->
      <div class="col-md-9 d-flex flex-column justify-content-between">
        <div>
          <h1 class="display-6 fw-normal mb-1">{{ item.name }}</h1>
          
          <!-- Könyv adatai táblázatszerű blokk -->
          
            <div class="card-header bg-transparent py-2 border-0 text-muted small">{{ item.cuisine }} * {{ item.city }}</div>
            
              
                <div class="col-sm-6 mb-2 mb-sm-0">
                  <strong>Árszint:</strong>
                  <span
                    v-for="level in 4"
                    :key="level"
                    class="ms-1 fw-bold"
                    :class="level <= item.priceLevel ? 'text-dark' : 'text-secondary opacity-25'"
                  >Ft</span>
      
          </div>

          

          <!-- Értékelések szekció -->
          <div class="d-flex align-items-center mb-1 fs-4">
            <span class="me-2" aria-label="Csillagos értékelés">
              <span
                v-for="star in 5"
                :key="star"
                :class="star <= rating ? 'text-warning' : 'text-secondary'"
                aria-hidden="true"
              >★</span>
            </span>
            <span class="fw-bold">{{ rating }}/5</span>
          </div>

          <div class="col-sm-6 mb-2 mb-sm-0 d-flex align-items-center gap-2">
            <span><strong>Férőhely:</strong> {{ item.seats }}</span>
            <span v-if="item.seats < 30" class="badge text-bg-secondary">Kis étterem</span>
            <span v-else-if="item.seats < 60" class="badge text-bg-secondary">Közepes</span>
            <span v-else class="badge text-bg-secondary">Nagy</span>
          </div>

                <div class="form-check mb-3">
          <input id="delivery" class="form-check-input" type="checkbox" :checked="item.delivery" disabled/>
          <label class="form-check-label" for="delivery">
            Házhozszállítás
          </label>
        </div>

                <p v-if="item.vegetarianFriendly" class="fs-3 fw-bold mb-3">
                  <span class="badge text-bg-success fs-6">Vegetáriánus barát</span>
                </p>
          <!-- Leírás -->
          <h4 class="h5 fw-bold mb-2">Leírás</h4>
          <p class="text-secondary lh-base mb-4 fs-6 text-justify">
            {{ item.description }}
          </p>
        </div>
        

        <!-- Akció gombok alul -->
        <div class="d-flex gap-2 pt-3 border-top border-light-subtle">
          <RouterLink to="/restaurants" class="btn btn-secondary px-4">
            Vissza az éttermekhez
          </RouterLink>
        </div>
      </div>
    </div>
  </section>

  <div v-else class="alert alert-warning mt-4 text-center">
    A keresett étterm nem található (ID: {{ id }}).
  </div>
</template>
