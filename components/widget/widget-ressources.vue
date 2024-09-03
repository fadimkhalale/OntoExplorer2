<template>
  <CardBaseWidget title="Ressourcen">
    <div id="app">
    <table v-if="instanzen.length">
      <thead>
        <tr>
          <th>Person</th>
          <th v-if="listAttribute.includes('type')">Type</th>
          <th v-if="listAttribute.includes('label')">Label</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="instanz in pagedInstanzen" :key="instanz.person.value">
          <td>
            <a :href="instanz.person.value" target="_blank">{{ instanz.person.value }}</a>
          </td>
          <td v-if="listAttribute.includes('type')">{{ instanz.type ? instanz.type.value : '-'}}</td>
          <td v-if="listAttribute.includes('label')">{{ instanz.label ? instanz.label.value : '-' }}</td>
        </tr>
      </tbody>
    </table>

    <p v-else>Keine Daten verfügbar</p>
</div>
<div class="pagination-container">
  <Paginator :page="page" :pageCount="totalPages" @update:page="page = $event" />
</div>
</CardBaseWidget>
</template>

<script setup lang="ts">
import { defineComponent, ref, computed, onMounted } from 'vue'
import Paginator from '@/components/paginator.vue';

// Typdefinition für die Struktur von result.results.bindings
interface Instanz {
    person: { value: string };
    type?: { value: string };  
    label?: { value: string }; 
}

interface Binding {
  person: { value: string };
  type?: { value: string };  
  label?: { value: string }; 
}

const instanzen = ref<Instanz[]>([])
type Attribute = 'label' | 'type';
let listAttribute: Attribute[] = ['label']; // kann beide Attribute oder einzelne enthalten
const page = ref(1)
const itemsPerPage = 10

// totale Sietenanzahl wird berechnet
const totalPages = computed(() => Math.ceil(instanzen.value.length / itemsPerPage))

// anzuzeigende Instanzen werden berechnet basierend auf aktuelle Seite
const pagedInstanzen = computed(() => {
  const start = (page.value - 1) * itemsPerPage
  const end = start + itemsPerPage
  return instanzen.value.slice(start, end)
})

// Fügt Attribut rein wenn noch nicht vorhanden, wenn vorhanden wird es rausgenommen
function editAttributes(attr: Attribute){
  if(listAttribute.includes(attr)){
    listAttribute = listAttribute.filter(item => item !== attr);
  } else {
    listAttribute.push(attr);
  }
}

async function ladeDaten() {
  const query = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT DISTINCT ?person ?type ?label WHERE {
    ?person a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in> .
    OPTIONAL { ?person rdf:type ?type. }
    OPTIONAL { ?person rdfs:label ?label. }
  }
  LIMIT 100
`;
  const endpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql';
  try {
    const response = await fetch(endpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({ query })
    });
    const result = await response.json();

    // Entfernen von doppelten Einträgen
    const uniqueValues = Array.from(new Set(
    (result.results.bindings as Binding[]).map((item) => item.person.value)
    ));

    instanzen.value = (result.results.bindings as Binding[]).map((item) => ({
      person: { value: item.person.value },
      type: item.type ? { value: item.type.value } : undefined, 
      label: item.label ? { value: item.label.value } : undefined 
    }));


  } catch (error) {
    console.error('Fehler beim Laden der Daten:', error);
  }
}

onMounted(ladeDaten)
</script>

<style scoped>
#app {
  font-family: Arial, sans-serif;
  margin: 20px;
  display: flex;
  justify-content: center;
}

table {
  width: 100%;
  max-width: 800px;
  border-collapse: collapse;
  margin-top: 20px;
}

thead {
  background-color: #f4f4f4;
}

th, td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #ddd;
}

th {
  background-color: #4CAF50;
  color: white;
}

td a {
  color: #1a73e8;
  text-decoration: none;
  word-break: break-word;
}

td a:hover {
  text-decoration: underline;
}

p {
  text-align: center;
  color: #666;
  margin-top: 20px;
}

@media (max-width: 600px) {
  th, td {
    padding: 8px;
    font-size: 14px;
  }

  table {
    width: 100%;
    font-size: 12px;
  }
  
  .pagination-container {
    margin-top: 20px;
    text-align: center; /* Zentriert den Paginator horizontal */
  }
}
</style>

