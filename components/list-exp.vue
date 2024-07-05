<script setup lang="ts">
import { ref } from 'vue';

const items = ref([
  ["sub","pred","obj"],
  ["sub","pred","obj"],
]);

const removeItem = (index: number) => {
  items.value.splice(index, 1);
};
</script>

<template>
  <ul>
    <li v-for="(item, index) in items" :key="index">
      {{ item }}
      <TripleDeleteButton v-bind:triple="item" />
    </li>
  </ul>
</template>
