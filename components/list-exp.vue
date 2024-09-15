<script setup lang="ts">
import { ref, onMounted } from 'vue';
import dummy from '../data/dummy.json';

const results = dummy.results.bindings;
const items = ref([]);
const rdfTriples = ref([]);

// Function to fetch all triples from the RDF database
const fetchRDFTriples = async () => {
  const response = await fetch('http://localhost:9030/DeletedData/query', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/sparql-query',
    },
    body: `
      PREFIX ex: <http://example.org/>
      SELECT ?sub ?pred ?obj WHERE {
        ?sub ?pred ?obj .
      }
    `,
  });

  const data = await response.json();
  return data.results.bindings.map(binding => [
    binding.sub.value,
    binding.pred.value,
    binding.obj.value,
  ]);
};

// Function to compare and filter triples
const filterTriples = (rdfTriples, dummyTriples) => {
  return dummyTriples.filter(dummyTriple => {
    return !rdfTriples.some(rdfTriple => {
      return (
        rdfTriple[0] === dummyTriple[0] &&
        rdfTriple[1] === dummyTriple[1] &&
        rdfTriple[2] === dummyTriple[2]
      );
    });
  });
};

// Fetch RDF triples and filter on component mount
const refreshList = async () => {
  rdfTriples.value = await fetchRDFTriples();
  items.value = filterTriples(rdfTriples.value, results.map(result => [
    result.sub.value,
    result.pred.value,
    result.obj.value,
  ]));
};

onMounted(() => {
  refreshList();
});

// Function to remove an item from the list
const removeItem = (index: number) => {
  items.value.splice(index, 1);
};
</script>

<template>
  <ul>
    <li v-for="(item, index) in items" :key="index">
      {{ item }}
      <TripleDeleteButton v-bind:triple="item" @deleted="refreshList" />
    </li>
  </ul>
</template>

