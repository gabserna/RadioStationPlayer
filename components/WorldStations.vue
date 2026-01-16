<script setup>
import { ref, onMounted, computed, watch, onUnmounted } from 'vue'

const countries = ref([])
const stations = ref([])
const genreFilter = ref('')
const selectedCountry = ref(null)
const currentStream = ref(null)
const metadata = ref(null)

// Interval para actualizar metadata
let interval = null

// Format country to show name + stations count
const countriesFormatted = computed(() =>
  countries.value.map((c) => ({
    ...c,
    displayName: `${c.name} (${c.stationcount} estaciones)`,
  })),
)

// Load countries on mount
onMounted(async () => {
  try {
    const res = await fetch('https://de1.api.radio-browser.info/json/countries')
    countries.value = await res.json()
    // console.log('Países 🌎:', countries.value.map((c) => c.name))
  } catch (error) {
    console.error('Error loading countries', error)
  }
})

// Load stations by country
const loadStations = async (countryName) => {
  if (!countryName) return
  try {
    const res = await fetch(
      `https://de1.api.radio-browser.info/json/stations/bycountryexact/${countryName}`,
    )
    const data = await res.json()
    stations.value = data.filter((s) => s.url_resolved)
    genreFilter.value = ''
  } catch (error) {
    console.error('Error loading stations', error)
  }
}

// Play selected station
const playStation = (station) => {
  if (!station?.url_resolved) return
  currentStream.value = station.url_resolved
  metadata.value = {
    name: station.name,
    country: station.country,
    state: station.state,
    language: station.language,
    homepage: station.homepage,
    tags: station.tags,
    listeners: station.listeners,
    votes: station.votes,
    favicon: station.favicon,
  }
}

// Update metadata every x seconds
watch(currentStream, () => {
  if (interval) clearInterval(interval)
  if (!currentStream.value) return

  interval = setInterval(() => {
    const station = stations.value.find((s) => s.url_resolved === currentStream.value)
    if (station) {
      metadata.value = {
        name: station.name,
        country: station.country,
        state: station.state,
        language: station.language,
        homepage: station.homepage,
        tags: station.tags,
        listeners: station.listeners,
        votes: station.votes,
        favicon: station.favicon,
      }
    }
  }, 15000) // each 15 seconds
})

// Clean up interval on unmount
onUnmounted(() => {
  if (interval) clearInterval(interval)
})

// Watch to load stations when country changes
watch(selectedCountry, (newCountry) => {
  loadStations(newCountry)
})

// dinamic metadata
const visibleFields = computed(() => {
  if (!metadata.value) {
    console.log('metadata.value está vacío:', metadata.value)
    return []
  }
  console.log('metadata.value:', metadata.value)

  return [
    { key: 'name', label: 'Station', value: metadata.value.name },
    { key: 'country', label: 'Country', value: metadata.value.country },
    { key: 'state', label: 'State', value: metadata.value.state },
    { key: 'language', label: 'Language', value: metadata.value.language },
    { key: 'homepage', label: 'Website', value: metadata.value.homepage },
    { key: 'tags', label: 'Genres', value: metadata.value.tags },
    { key: 'listeners', label: 'Listeners', value: metadata.value.listeners },
    { key: 'votes', label: 'Votes', value: metadata.value.votes },
  ].filter((field) => field.value)
})

// not listed countries for buttons
const bttnCountries = [
  { label: 'México', value: 'Mexico', icon: '🇲🇽' },
  { label: 'USA', value: 'The United States Of America', icon: '🇺🇸' },
  { label: 'Russia', value: 'The Russian Federation', icon: '🇷🇺' },
  { label: 'Italy', value: 'Italy', icon: '🇮🇹' },
  { label: 'Netherlands', value: 'The Netherlands', icon: '🇳🇱' },
  { label: 'Slovakia', value: 'Slovakia', icon: '🇸🇰' },
  { label: 'Türkiye', value: 'Türkiye', icon: '🇹🇷' },
]
</script>

<template>
  <v-container class="pa-4" style="background: #121212; color: #fff">
    <v-row>
      <v-toolbar density="compact">
        <!-- Contenedor flex que centra todo horizontalmente -->
        <div class="d-flex justify-center w-100">
          <v-btn
            v-for="country in bttnCountries"
            :key="country.value"
            color="grey-darken-3"
            size="small"
            icon
            @click="loadStations(country.value)"
          >
            <span class="text-lg">{{ country.icon }}</span>
            <v-tooltip activator="parent" location="bottom">
              {{ country.label }}
            </v-tooltip>
          </v-btn>
        </div>
      </v-toolbar>

      <v-col cols="12" md="6">
        <!-- Autocomplete by country -->
        <v-autocomplete
          v-model="selectedCountry"
          :items="countriesFormatted"
          item-title="displayName"
          item-value="name"
          label="Select a country"
          clearable
          variant="outlined"
          density="compact"
          :list-props="{ itemsPerPage: -1 }"
        />

        <!-- Filter by genre -->
        <v-text-field
          v-model="genreFilter"
          label="Filter by genre"
          outlined
          dense
          class="mt-3"
        ></v-text-field>
      </v-col>

      <v-col cols="12" md="6">
        <!-- Player -->
        <audio
          v-if="currentStream"
          :src="currentStream"
          controls
          autoplay
          style="width: 100%; margin-bottom: 10px"
        />

        <!-- show metadata -->
        <v-card v-if="metadata" class="pa-4 metadata-card" elevation="4">
          <div class="image-wrapper" v-if="metadata.favicon">
            <img :src="metadata.favicon" alt="Station logo" class="station-image" />
          </div>
          <div v-for="field in visibleFields" :key="field.key">
            <p class="my-0 py-0">
              <strong class="text-orange-darken-3">{{ field.label }}:</strong>
              {{ field.value }}
            </p>
          </div>
        </v-card>

        <!-- filtered stations list -->
        <v-list v-if="stations.length" style="max-height: 400px; overflow-y: auto" dense>
          <v-list-item
            v-for="station in stations.filter(
              (s) => !genreFilter || s.tags.toLowerCase().includes(genreFilter.toLowerCase()),
            )"
            :key="station.stationuuid"
          >
            <v-btn
              text
              color="green"
              @click="playStation(station)"
              class="justify-start"
              style="width: 100%; text-align: left"
            >
              ▶ {{ station.name }}
              <span v-if="station.tags" style="opacity: 0.7">({{ station.tags }})</span>
            </v-btn>
          </v-list-item>
        </v-list>
      </v-col>
    </v-row>
  </v-container>
</template>

<style scoped>
.v-autocomplete,
.v-text-field {
  background: #1e1e1e;
  color: #fff;
}

audio::-webkit-media-controls-panel {
  background-color: #1e1e1e;
}
.metadata-card {
  color: #00ff41;
}

.image-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 16px;
}

.station-image {
  width: 240px;
  height: 240px;
  object-fit: contain;
}
</style>
