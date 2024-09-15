<template>
  <n-data-table :columns="columns" :data="pagedData" :pagination="false" />
  <Paginator :page="page" :pageCount="pageCount" @pageChange="onPageChange" />
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import Paginator from '../Paginator.vue';

interface Instanz {
  person: { value: string };
  label?: { value: string };
  type?: { value: string };
}

const data = ref<Instanz[]>([])
const page = ref(1)
const pageSize = 10

const columns = [
  { title: 'Person', key: 'person', render(row: Instanz) { return row.person.value } },
  { title: 'Label', key: 'label', render(row: Instanz) { return row.label ? row.label.value : '-' } },
  { title: 'Type', key: 'type', render(row: Instanz) { return row.type ? row.type.value : '-' } },
]

const fetchData = async () => {
  const endpoint = 'DEIN_SPARQL_ENDPOINT_URL'
  const query = `PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
                 PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
                 SELECT DISTINCT ?person ?label ?type WHERE {
                   ?person a rdf:Person .
                   OPTIONAL { ?person rdfs:label ?label }
                   OPTIONAL { ?person rdf:type ?type }
                 } LIMIT 100`
  
  const response = await $fetch(endpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ query })
  }) as { results: { bindings: any[] } };

  data.value = response.results.bindings.map(item => ({
    person: { value: item.person.value },
    label: item.label ? { value: item.label.value } : undefined,
    type: item.type ? { value: item.type.value } : undefined,
  }))
}

onMounted(fetchData)

const pageCount = computed(() => Math.ceil(data.value.length / pageSize))
const pagedData = computed(() => data.value.slice((page.value - 1) * pageSize, page.value * pageSize))

function onPageChange(newPage: number) {
  page.value = newPage
}
</script>
