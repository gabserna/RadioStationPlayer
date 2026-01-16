<script setup>
import { ref, computed, watch, onUnmounted } from 'vue'

const searchName = ref('')
const stations = ref([])
const currentStream = ref(null)
const metadata = ref(null)

let interval = null

const searchStations = async () => {
  if (!searchName.value) {
    stations.value = []
    return
  }

  try {
    const res = await fetch(
      `https://all.api.radio-browser.info/json/stations/byname/${encodeURIComponent(
        searchName.value,
      )}`,
    )

    const data = await res.json()

    // only stations with a valid stream URL
    stations.value = data.filter((s) => s.url_resolved)
  } catch (error) {
    console.error('Error buscando estaciones', error)
  }
}

// play selected station
const playStation = (station) => {
  if (!station?.url_resolved) return

  currentStream.value = station.url_resolved

  metadata.value = {
    name: station.name,
    url: station.url,
    url_resolved: station.url_resolved,
    homepage: station.homepage,
    favicon: station.favicon,
    tags: station.tags,
    country: station.country,
    countrycode: station.countrycode,
    iso_3166_2: station.iso_3166_2,
    state: station.state,
    language: station.language,
    languagecodes: station.languagecodes,
    votes: station.votes,
    lastchangetime: station.lastchangetime,
    lastchangetime_iso8601: station.lastchangetime_iso8601,
    geo_lat: station.geo_lat,
    geo_long: station.geo_long,
  }
}

//update metadata every 15 seconds
watch(currentStream, () => {
  if (interval) clearInterval(interval)
  if (!currentStream.value) return

  interval = setInterval(() => {
    const station = stations.value.find((s) => s.url_resolved === currentStream.value)
    if (station) playStation(station)
  }, 15000)
})

// clear interval on unmount
onUnmounted(() => {
  if (interval) clearInterval(interval)
})

//metadata fields to show
const visibleFields = computed(() => {
  if (!metadata.value) return []

  return [
    { key: 'name', label: 'Station', value: metadata.value.name },
    { key: 'country', label: 'Country', value: metadata.value.country },
    { key: 'state', label: 'State', value: metadata.value.state },
    { key: 'language', label: 'Language', value: metadata.value.language },
    { key: 'languagecodes', label: 'Language Codes', value: metadata.value.languagecodes },
    { key: 'tags', label: 'Tags', value: metadata.value.tags },
    { key: 'votes', label: 'Votes', value: metadata.value.votes },
    { key: 'homepage', label: 'Website', value: metadata.value.homepage },
    { key: 'lastchangetime', label: 'Last Update', value: metadata.value.lastchangetime },
    { key: 'geo_lat', label: 'Latitude', value: metadata.value.geo_lat },
    { key: 'geo_long', label: 'Longitude', value: metadata.value.geo_long },
  ].filter((f) => f.value !== null && f.value !== '')
})
</script>

<template>
  <v-container class="pa-4" style="background: #121212; color: #fff">
    <v-row>
      <v-col cols="12" md="6">
        <v-text-field
          v-model="searchName"
          label="Search station by name"
          variant="outlined"
          density="compact"
          clearable
          @keyup.enter="searchStations"
        />

        <v-btn color="orange-darken-3" class="mt-2" block @click="searchStations"> Buscar </v-btn>

        <v-list
          v-if="stations.length"
          class="mt-4"
          style="max-height: 400px; overflow-y: auto"
          dense
        >
          <v-list-item v-for="station in stations" :key="station.stationuuid">
            <v-btn
              text
              color="green"
              class="justify-start"
              style="width: 100%; text-align: left"
              @click="playStation(station)"
            >
              ▶ {{ station.name }}
            </v-btn>
          </v-list-item>
        </v-list>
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

        <!-- Metadata -->
        <v-card v-if="metadata" class="pa-4 metadata-card" elevation="4">
          <div class="image-wrapper" v-if="metadata.favicon">
            <img :src="metadata.favicon" alt="Station logo" class="station-image" />
          </div>

          <div v-for="field in visibleFields" :key="field.key">
            <p class="my-0">
              <strong class="text-orange-darken-3"> {{ field.label }}: </strong>
              {{ field.value }}
            </p>
          </div>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<style scoped>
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
  margin-bottom: 16px;
}

.station-image {
  width: 200px;
  height: 200px;
  object-fit: contain;
}
</style>
