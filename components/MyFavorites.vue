<template>
  <v-card class="pa-4" style="background: #121212; color: #fff; max-width: 400px; margin: auto">
    <div style="text-align: center; padding: 0; margin: 0">
      <h1>iHeartRadio Latino 106.3 Salt Lake</h1>
      <p>(solo con vpn!)</p>
    </div>
    <!-- Player iHeartRadio -->
    <iframe
      id="iheart"
      height="100"
      allow="autoplay"
      src="https://www.iheart.com/live/latino-1063-7697/?embed=true"
      frameborder="0"
    >
    </iframe>

    <h1>A ver si jala este link????</h1>
    <audio id="streamPlayer" controls>
      <source src="https://www.iheart.com/live/latino-1063-7697" type="audio/mpeg" />
    </audio>

    <!-- Player stream mp3 -->
    <h1>QFM Radio Cancun</h1>
    <audio id="streamPlayer" controls>
      <source src="http://5.135.183.124:8013/stream" type="audio/mpeg" />
    </audio>
  </v-card>
</template>

<style scoped>
body {
  background: #000;
  color: #fff;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  font-family: Arial, Helvetica, sans-serif;
  gap: 16px;
}

h1 {
  font-size: 1.1rem;
  opacity: 0.8;
}

iframe,
audio {
  width: 320px;
  border-radius: 6px;
}

button {
  padding: 8px 14px;
  background: #1db954;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  color: #000;
  font-weight: bold;
}
</style>
