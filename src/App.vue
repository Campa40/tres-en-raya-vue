<script setup>
import { computed, ref } from 'vue'

const board = ref(Array(9).fill(null))
const currentPlayer = ref('X')
const scoreX = ref(0)
const scoreO = ref(0)
const draws = ref(0)

const winningCombinations = [
  [0, 1, 2],
  [3, 4, 5],
  [6, 7, 8],
  [0, 3, 6],
  [1, 4, 7],
  [2, 5, 8],
  [0, 4, 8],
  [2, 4, 6]
]

const winner = computed(() => {
  for (const [a, b, c] of winningCombinations) {
    if (board.value[a] && board.value[a] === board.value[b] && board.value[a] === board.value[c]) {
      return board.value[a]
    }
  }

  return null
})

const isDraw = computed(() => {
  return board.value.every((cell) => cell !== null) && !winner.value
})

const gameFinished = computed(() => {
  return winner.value !== null || isDraw.value
})

const message = computed(() => {
  if (winner.value) {
    return `Ha ganado el jugador ${winner.value}`
  }

  if (isDraw.value) {
    return 'La partida ha terminado en empate'
  }

  return `Turno del jugador ${currentPlayer.value}`
})

function playTurn(index) {
  if (board.value[index] !== null || gameFinished.value) {
    return
  }

  board.value[index] = currentPlayer.value

  if (winner.value === 'X') {
    scoreX.value++
    return
  }

  if (winner.value === 'O') {
    scoreO.value++
    return
  }

  if (isDraw.value) {
    draws.value++
    return
  }

  currentPlayer.value = currentPlayer.value === 'X' ? 'O' : 'X'
}

function resetGame() {
  board.value = Array(9).fill(null)
  currentPlayer.value = 'X'
}

function resetScore() {
  scoreX.value = 0
  scoreO.value = 0
  draws.value = 0
  resetGame()
}
</script>

<template>
  <main class="page">
    <section class="game-card">
      <h1>Tres en raya</h1>
      <p class="subtitle">Juego realizado con Vue.js</p>

      <div class="scoreboard">
        <div>
          <span>Jugador X</span>
          <strong>{{ scoreX }}</strong>
        </div>
        <div>
          <span>Empates</span>
          <strong>{{ draws }}</strong>
        </div>
        <div>
          <span>Jugador O</span>
          <strong>{{ scoreO }}</strong>
        </div>
      </div>

      <p class="message" :class="{ finished: gameFinished }">
        {{ message }}
      </p>

      <div class="board">
        <button
          v-for="(cell, index) in board"
          :key="index"
          class="cell"
          :class="{ x: cell === 'X', o: cell === 'O' }"
          :disabled="cell !== null || gameFinished"
          @click="playTurn(index)"
        >
          {{ cell }}
        </button>
      </div>

      <div class="actions">
        <button class="primary-button" @click="resetGame">Reiniciar partida</button>
        <button class="secondary-button" @click="resetScore">Reiniciar marcador</button>
      </div>
    </section>
  </main>
</template>
