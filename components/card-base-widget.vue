<template>
  <div id="app">
    <table v-if="instanzen.length">
      <thead>
        <tr>
          <th>Person</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="instanz in instanzen" :key="instanz.person.value">
          <td>
            <a :href="instanz.person.value" target="_blank">{{ instanz.person.value }}</a>
          </td>
        </tr>
      </tbody>
    </table>
    <p v-else>Keine Daten verfügbar</p>
  </div>
</template>
<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Instanz {
  person: { value: string };
}

const instanzen = ref<Instanz[]>([])

async function ladeDaten() {
  const query = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    SELECT DISTINCT ?person WHERE {
      ?person a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in> .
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

    // Typdefinition für die Struktur von result.results.bindings
    interface Binding {
      person: { value: string };
    }

    // Entfernen von doppelten Einträgen
    const uniqueValues = Array.from(new Set(
      (result.results.bindings as Binding[]).map((item) => item.person.value)
    ));

    instanzen.value = uniqueValues.map((value: string) => ({ person: { value } }));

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
}
</style>
