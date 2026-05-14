<script setup>
import { ref, computed } from 'vue';

const size = ref(5); // Taille par défaut 5x5
const numbers = ref([]);
const nextExpected = ref(1);
const gameActive = ref(false);

// Générer et mélanger la table
const generateTable = () => {
  const total = size.value * size.value;
  const list = Array.from({ length: total }, (_, i) => i + 1);

  // Mélange Fisher-Yates
  for (let i = list.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [list[i], list[j]] = [list[j], list[i]];
  }

  numbers.value = list;
  nextExpected.value = 1;
  gameActive.value = true;
};

// Vérifier le clic
const checkNumber = (num) => {
  if (!gameActive.value) return;

  if (num === nextExpected.value) {
    nextExpected.value++;

    // Condition de victoire
    if (nextExpected.value > size.value * size.value) {
      alert("Bravo ! Table terminée.");
      gameActive.value = false;
    }
  }
};
</script>

<template>
  <div class="schulte-container">
    <button @click="generateTable">Démarrer une partie</button>

    <p v-if="gameActive">Cherchez le nombre : {{ nextExpected }}</p>

    <!-- Utilisation du Ternary Operator pour la classe dynamique -->
    <div
        class="grid"
        :style="{ '--grid-size': size }"
    >
      <div
          v-for="n in numbers"
          :key="n"
          class="cell"
          :class="n < nextExpected ? 'found' : ''"
          @click="checkNumber(n)"
      >
        {{ n }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.grid {
  display: grid;
  /* Utilise la variable réactive pour définir les colonnes */
  grid-template-columns: repeat(var(--grid-size), 1fr);
  gap: 8px;
  width: 300px;
  margin: 20px auto;
}

.cell {
  aspect-ratio: 1 / 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #ccc;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.2s;
}

.cell:hover { background-color: #f0f0f0; }

/* Style appliqué via le ternaire si le nombre est déjà trouvé */
.cell.found {
  background-color: #d4edda;
  color: #155724;
  border-color: #c3e6cb;
  cursor: default;
}
</style>