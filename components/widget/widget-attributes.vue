<script setup lang="ts">
import { ref } from 'vue'

// Initialisiere ein Array von Buttons mit einem Status für jeden Button
const buttons = ref<{ isActive: boolean }[]>([
  { isActive: false },
  { isActive: false },
  { isActive: false },
  // Füge hier weitere Buttons hinzu, wenn gewünscht
])

// Funktion zum Umschalten des Status eines Buttons
function toggleButton(index: number) {
  buttons.value[index].isActive = !buttons.value[index].isActive
}
</script>

<template>
  <CardBaseWidget title="Attribute">
    <div class="button-container">
      <button
        v-for="(button, index) in buttons"
        :key="index"
        class="attribute-button" :class="[{ active: button.isActive }]"
        @click="toggleButton(index)"
      >
        {{ button.isActive ? `Button ${index + 1} Active` : `Button ${index + 1} Inactive` }}
      </button>
    </div>
  </CardBaseWidget>
</template>

<style scoped>
.button-container {
  display: flex;
  justify-content: center;
  margin-top: 20px;
}

.attribute-button {
  box-sizing: border-box;
  font-size: 16px;
  margin: 0.25em;
  font-weight: bold;
  display: inline-block;
  flex-grow: 1;
  flex-shrink: 1;
  color: #000; /* Textfarbe */
  background-color: #fff; /* Hintergrundfarbe für den inaktiven Zustand */
  border: 1px solid #f2f5f3;
  box-shadow: 1px 1px 4px #000;
  background: #9f9f9f;
  border-radius: 4px;
  padding: 3px;
  text-align: center;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.attribute-button.active {
  background: #5c9894; /* Hintergrundfarbe für den aktiven Zustand */
  border-color: #5c9894;
  color: #f2f5f3;
}

.attribute-button:hover {
  background-color: #f0f0f0; /* Hellgrau beim Hover */
}

.attribute-button.active:hover {
  background-color: #bbb; /* Etwas dunkleres Grau für den aktiven Zustand beim Hover */
}

.attribute-button:active {
  background-color: #e0e0e0; /* Noch helleres Grau beim Klicken */
}

.attribute-button.active:active {
  background-color: #aaa; /* Noch dunkleres Grau für den aktiven Zustand beim Klicken */
}
</style>
