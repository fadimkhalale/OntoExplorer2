<script setup lang="ts">
import { ref } from 'vue';
import { NInput, NButton, NCard } from 'naive-ui';

// Text Filter
const filterText = ref('');

const filterAnwenden = () => {
  console.log('Filter angewendet:', filterText.value);
};

// Dropdown Filter -> Hier dann Möglichkeit der Auswahl nach was gefiltert wird
const options = [
  { label: 'Option 1', value: 'option1' },
  { label: 'Option 2', value: 'option2' },
  { label: 'Option 3', value: 'option3' },
  { label: 'Option 4', value: 'option4' }
];

// Ausgewählte Option
const selectedOption = ref(null);

</script>



<template>
  <n-card title="Filter">
    <n-input v-model="filterText" placeholder="Filter eingeben" />
    <n-select v-model="selectedOption" :options="options" placeholder="Bitte auswählen" style="margin-top: 16px; width: 100%;" />
    <n-button @click="filterAnwenden" style="margin-top: 16px; width: 100%">Filter anwenden</n-button>
  </n-card>
  
</template>

<style scoped>

</style>

