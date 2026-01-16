<script setup>
import { ref } from 'vue'

import WorldStations from '/components/WorldStations.vue'
import MyFavorites from '/components/MyFavorites.vue'
import SearchStationByName from '/components/SearchStationByName.vue'
import PerVotes from '/components/PerVotes.vue'

const tab = ref(0)
</script>

<template>
  <v-container class="pa-4" style="background: #121212; color: #fff">
    <h1 class="text-center my-2 text-blue-accent-3">📻 Radio Stations of the World 🎙️</h1>

    <!-- Tabs -->
    <v-tabs class="text-pink-accent-3" v-model="tab" dark grow>
      <v-tab>World Stations</v-tab>
      <v-tab>Favorites</v-tab>
      <v-tab>Search by Name</v-tab>
      <v-tab>Popular</v-tab>
    </v-tabs>

    <div class="mt-4">
      <WorldStations v-if="tab === 0" class="mt-4" />
      <MyFavorites v-if="tab === 1" class="mt-4" />
      <SearchStationByName v-if="tab === 2" class="mt-4" />
      <PerVotes v-if="tab === 3" class="mt-4" />
    </div>
  </v-container>
</template>

<style scoped></style>
