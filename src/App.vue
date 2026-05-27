<script setup>
import { ref } from 'vue'

const words = ref([
  { word: "Cat", emoji: "🐱", matched: false },
  { word: "Apple", emoji: "🍎", matched: false },
  { word: "Car", emoji: "🚗", matched: false },
  { word: "Dog", emoji: "🐶", matched: false }
])

const emojis = ref([
  { emoji: "🐶", word: "Dog", matched: false },
  { emoji: "🚗", word: "Car", matched: false },
  { emoji: "🍎", word: "Apple", matched: false },
  { emoji: "🐱", word: "Cat", matched: false }
])

const selectedWord = ref(null)
const selectedEmoji = ref(null)
const score = ref(0)
const message = ref("")

function selectWord(item) {
  if (item.matched) return
  selectedWord.value = item
  checkMatch()
}

function selectEmoji(item) {
  if (item.matched) return
  selectedEmoji.value = item
  checkMatch()
}

function checkMatch() {
  if (!selectedWord.value || !selectedEmoji.value) return

  if (selectedWord.value.word === selectedEmoji.value.word) {
    selectedWord.value.matched = true
    selectedEmoji.value.matched = true
    score.value++
    message.value = "✔ Correct Match!"
  } else {
    message.value = "❌ Wrong Match!"
  }

  selectedWord.value = null
  selectedEmoji.value = null

  checkWin()
}

function checkWin() {
  if (score.value === words.value.length) {
    message.value = "🎉 You Win the Game!"
  }
}

function resetGame() {
  words.value.forEach(w => w.matched = false)
  emojis.value.forEach(e => e.matched = false)
  score.value = 0
  message.value = ""
}
</script>

<template>
  <div class="container">
    <h1>🧩 Word Puzzle Game</h1>

    <h2>Score: {{ score }}</h2>
    <h3>{{ message }}</h3>

    <div class="game">

      <!-- WORDS -->
      <div class="column">
        <h2>Words</h2>
        <div
          v-for="item in words"
          :key="item.word"
          class="card"
          :class="{ done: item.matched }"
          @click="selectWord(item)"
        >
          {{ item.word }}
        </div>
      </div>

      <!-- EMOJIS -->
      <div class="column">
        <h2>Emojis</h2>
        <div
          v-for="item in emojis"
          :key="item.emoji"
          class="card"
          :class="{ done: item.matched }"
          @click="selectEmoji(item)"
        >
          {{ item.emoji }}
        </div>
      </div>

    </div>

    <button @click="resetGame" class="reset">
      Restart Game
    </button>
  </div>
</template>

<style>
.container {
  text-align: center;
  font-family: Arial;
  padding: 20px;
}

.game {
  display: flex;
  justify-content: center;
  gap: 50px;
  margin-top: 20px;
}

.column {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.card {
  padding: 15px;
  border: 2px solid #333;
  border-radius: 10px;
  cursor: pointer;
  width: 120px;
  transition: 0.2s;
}

.card:hover {
  transform: scale(1.05);
}

.done {
  background: lightgreen;
  pointer-events: none;
}

.reset {
  margin-top: 20px;
  padding: 10px 20px;
  border: none;
  background: black;
  color: white;
  cursor: pointer;
}
</style>