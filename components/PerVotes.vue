<script setup>
import { ref, computed, onMounted, watch, onUnmounted } from 'vue'
const stations = ref([])
const currentStream = ref(null)
const metadata = ref(null)

let interval = null
const fetchTopStations = async () => {
  try {
    const res = await fetch('https://all.api.radio-browser.info/json/stations/topvote')

    const data = await res.json()

    // solo estaciones con stream válido y más de 1000 votos
    stations.value = data.filter((s) => s.url_resolved && Number(s.votes) > 1000)
  } catch (error) {
    console.error('Error cargando estaciones populares', error)
  }
}

// reproducir estación seleccionada
const playStation = (station) => {
  if (!station?.url_resolved) return

  currentStream.value = station.url_resolved

  // metadata solicitada
  metadata.value = {
    changeuuid: station.changeuuid,
    stationuuid: station.stationuuid,
    name: station.name,
    url: station.url,
    url_resolved: station.url_resolved,
    homepage: station.homepage,
    favicon: station.favicon,
    tags: station.tags,
    country: station.country,
    countrycode: station.countrycode,
    state: station.state,
    language: station.language,
    languagecodes: station.languagecodes,
    votes: station.votes,
    lastchangetime: station.lastchangetime,
    lastchangetime_iso8601: station.lastchangetime_iso8601,
    lastchecktime: station.lastchecktime,
    lastchecktime_iso8601: station.lastchecktime_iso8601,
  }
}

// actualizar metadata cada 15 segundos
watch(currentStream, () => {
  if (interval) clearInterval(interval)
  if (!currentStream.value) return

  interval = setInterval(() => {
    const station = stations.value.find((s) => s.url_resolved === currentStream.value)
    if (station) playStation(station)
  }, 15000)
})

// limpiar intervalo al desmontar
onUnmounted(() => {
  if (interval) clearInterval(interval)
})

// dinamic metadata
const visibleFields = computed(() => {
  if (!metadata.value) return []

  return [
    { label: 'Station', value: metadata.value.name },
    { label: 'Country', value: metadata.value.country },
    { label: 'State', value: metadata.value.state },
    { label: 'Language', value: metadata.value.language },
    { label: 'Language Codes', value: metadata.value.languagecodes },
    { label: 'Tags', value: metadata.value.tags },
    { label: 'Votes', value: metadata.value.votes },
    { label: 'Website', value: metadata.value.homepage },
    { label: 'Last Change', value: metadata.value.lastchangetime },
  ].filter((f) => f.value)
})

// cargar estaciones al montar
onMounted(fetchTopStations)
</script>

<template>
  <v-container class="pa-4" style="background: #121212; color: #fff">
    <v-row>
      <v-col cols="12" md="6">
        <h3 class="text-orange-darken-3 mb-2">Top Voted Stations</h3>

        <!-- Chips clickeables -->
        <v-chip-group column>
          <v-chip
            v-for="station in stations"
            :key="station.stationuuid"
            class="ma-1"
            color="green"
            text-color="black"
            @click="playStation(station)"
          >
            ▶ {{ station.name }} ({{ station.votes }})
          </v-chip>
        </v-chip-group>
      </v-col>

      <v-col cols="12" md="6">
        <!-- Player -->
        <audio
          v-if="currentStream"
          :src="currentStream"
          controls
          autoplay
          style="width: 100%; margin-bottom: 12px"
        />

        <!-- Metadata -->
        <v-card v-if="metadata" class="pa-4 metadata-card" elevation="4">
          <div v-if="metadata.favicon" class="image-wrapper">
            <img :src="metadata.favicon" alt="Station logo" class="station-image" />
          </div>

          <p v-for="(field, index) in visibleFields" :key="index" class="my-1">
            <strong class="text-orange-darken-3"> {{ field.label }}: </strong>
            {{ field.value }}
          </p>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<style scoped>
.metadata-card {
  color: #00ff41;
}

.image-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 16px;
}

.station-image {
  width: 180px;
  height: 180px;
  object-fit: contain;
}

audio::-webkit-media-controls-panel {
  background-color: #1e1e1e;
}
</style>
