<script setup>
import { computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { useItemStore } from '../stores/itemStore'

const route = useRoute()
const id = computed(() => route.params.id)

const itemStore = useItemStore()

onMounted(() => {
  if (itemStore.items.length === 0) {
    itemStore.loadItems()
  }
})

const item = computed(() => itemStore.findById(id.value))

// Az értékelés 10-es skálán van.
const rating = computed(() => item.value?.rating ?? 4.5)
const ratingPercentage = computed(() => Math.max(0, Math.min(100, Number(rating.value) * 10)))

// Az ISBN szám kinyerése a borítókép URL-jéből (opcionális, ha nincs külön ISBN mező a JSON-ben)
const isbn = computed(() => {
  if (!item.value?.cover) return '0061122416'
  const match = item.value.cover.match(/isbn\/([0-9X]+)-M/)
  return match ? match[1] : '0061122416'
})
const yearsAgo = computed(() => (
  item.value?.releaseYear
    ? new Date().getFullYear() - Number(item.value.releaseYear)
    : null
))
const barColor = computed(() => {
  const r = Number(rating.value)
  return r >= 8 ? 'bg-success'
    : r >= 6 ? 'bg-warning'
    : 'bg-danger'
})
const festival = computed(() => 
new Date(item.value.nextFestival).toLocaleDateString('hu-HU', {
  year: 'numeric', month: 'long', day: 'numeric' })
)

const daysLeft = computed(() => {
  return Math.ceil((new Date(item.value.nextFestival) - new Date()) / (86400000))
})
const freePercent = computed(() => {
  const list = item.value?.attractions ?? []
  return list.length > 0
    ? Math.round(list.filter(a => a.free).length / list.length * 100)
    : 0
})

</script>

<template>
  <div v-if="itemStore.loading" class="text-center p-5">
    <div class="spinner-border text-primary" role="status"></div>
    <p class="mt-2">Város adatainak betöltése...</p>
  </div>

  <div v-else-if="itemStore.error" class="alert alert-danger mt-4" role="alert">
    {{ itemStore.error }}
  </div>

  <section v-else-if="item" class="card card-body mt-4 shadow border-0">
    <div class="row g-4 p-2">
      <div class="col-md-4 text-center">
        <img :src="item.photo" :alt="item.name" class="img-fluid rounded shadow-sm" />
      </div>
      <div class="col-md-8 d-flex flex-column justify-content-between">
        <div>
          <h1 class="display-6 fw-normal mb-1">{{ item.name }}</h1>
          <p v-if="item.nickname" class="fs-5 text-muted fst-italic mb-3">{{ item.nickname }}</p>
          <div class="card mb-4 bg-light border-light-subtle">
            <div class="card-header bg-transparent py-2 border-0 text-muted small">Város adatai</div>
            <div class="card-body py-2 border-top border-light-subtle">
              <div class="row">
                <div class="col-sm-6 mb-2">
                  <strong>Azonosító:</strong> {{ item.id }}
                </div>
                <div class="col-sm-6 mb-2">
                  <strong>Ország:</strong> {{ item.location.country }}
                </div>
                <div class="col-sm-6 mb-2">
                  <strong>Földrész:</strong> {{ item.location.continent }}
                </div>
                <div class="col-sm-6 mb-2">
                  <strong>Lakosság:</strong> {{ item.population.toLocaleString('hu-HU') }} fő
                </div>
              </div>
            </div>
          </div>
          <p class="mb-4">
            <strong>Következő fesztivál:</strong> {{ festival }} ({{ daysLeft }} nap múlva)
          </p>
          <h4 class="h5 fw-bold mb-2">Látnivalók</h4>
          <ul v-if="item.attractions?.length" class="list-unstyled">
            <li v-for="a in item.attractions" :key="a.name" class="form-check">
              <input class="form-check-input" type="checkbox" :checked="a.free" disabled />
              <label class="form-check-label">{{ a.name }} (ingyenes)</label>
            </li>
          </ul>
          <p v-else class="text-muted">Nincs megadott látnivaló</p>
          <p class="small text-muted mb-1">Ingyenes látnivalók aránya</p>
          <div class="progress mb-4" style="height: 22px;">
            <div class="progress-bar bg-success" :style="{ width: freePercent + '%' }">
              {{ freePercent }}%
            </div>
          </div>
        </div>
        <div class="d-flex gap-2 pt-3 border-top border-light-subtle">
          <RouterLink to="/cities" class="btn btn-secondary px-4">
            Vissza a városokhoz
          </RouterLink>
          <a
            v-if="item.website"
            :href="item.website"
            target="_blank"
            rel="noopener"
            class="btn btn-primary px-4"
          >Hivatalos oldal</a>
        </div>
      </div>
    </div>
  </section>

  <div v-else class="alert alert-warning mt-4 text-center">
    A keresett város nem található (ID: {{ id }}).
  </div>
</template>
