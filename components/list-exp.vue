<script setup lang="ts">
import { ref } from 'vue';
import dummy from '../data/dummy.json';

const results = dummy.results.bindings;

const items = ref([]);

for (let i = 0; i < results.length; i++) {
  const result = results[i];
  const sub = result.sub.value;
  const pred = result.pred.value;
  const obj = result.obj.value;
  items.value.push([sub, pred, obj]);
}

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
