<template>
  <div>
    <h3>Klassenhierarchie</h3>
    <ul>
      <li v-for="classItem in classes" :key="classItem.class.value">
        {{ classItem.label ? classItem.label.value : classItem.class.value }}
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface ClassItem {
  class: { value: string };
  label?: { value: string };
}

const classes = ref<ClassItem[]>([])

const fetchClasses = async () => {
  const endpoint = 'DEIN_SPARQL_ENDPOINT_URL'
  const query = `
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT ?class ?label WHERE {
      ?class a <http://www.w3.org/2002/07/owl#Class> .
      OPTIONAL { ?class rdfs:label ?label }
    }
  `

  const response = await $fetch(endpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ query })
  }) as { results: { bindings: any[] } };

  classes.value = response.results.bindings.map(item => ({
    class: { value: item.class.value },
    label: item.label ? { value: item.label.value } : undefined,
  }))
}

onMounted(fetchClasses)
</script>
