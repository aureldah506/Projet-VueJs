<script setup>
import { ref } from 'vue'

// La prop "test" que vous aviez déjà
defineProps({
  test: {
    type: String,
    required: true,
  },
});

// --- Toute la logique du score est ici ---

// 1. On crée la variable pour le score
const score = ref(0);

// 2. On crée la fonction pour augmenter
function increaseScore() {
  score.value++;
}

// 3. On crée la fonction pour diminuer
function decreaseScore() {
  if (score.value > 0) {
    score.value--;
  }
}
</script>

<template>
  <div class="new-file">
    <h2>{{ test }}</h2>
    
    <p class="score-display">Score : {{ score }}</p>

    <button @click="increaseScore">+</button>
    <button @click="decreaseScore">-</button>
  </div>
</template>

<style scoped>
.new-file {
  border: 1px solid #ccc;
  padding: 16px;
  margin: 10px;
  border-radius: 8px;
  background-color: #f9f9f9;
}
.score-display {
  font-size: 1.5em;
  font-weight: bold;
  margin: 15px 0;
}
button {
  margin: 0 5px;
  padding: 8px 16px;
  font-size: 1.2em;
  cursor: pointer;
}
</style>