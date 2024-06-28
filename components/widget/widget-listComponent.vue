<script setup lang="ts">
import { ref } from 'vue';

const items = ref([
  'Item 1',
  'Item 2',
  'Item 3',
  'Item 4'
]);

const removeItem = (index: number) => {
  items.value.splice(index, 1);
};
</script>

<template>
  <ul>
    <li v-for="(item, index) in items" :key="index">
      {{ item }}
      <button @click="removeItem(index)">Löschen</button>
    </li>
  </ul>
</template>