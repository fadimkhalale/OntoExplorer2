<script setup lang="ts">
import { ref, onMounted } from 'vue'

// Typdefinition für die Struktur von result.results.bindings
interface Instanz {
    person: { value: string };
    type?: { value: string };  // Optionales Feld
    label?: { value: string }; // Optionales Feld
}

interface Binding {
  person: { value: string };
  type?: { value: string };  // Optionales Feld
  label?: { value: string }; // Optionales Feld
}

/*-----------Attribute hinzufügen oder löschen-----------*/
type Attribute = 'label' | 'type';
let listAttribute: Attribute[] = ['label'];

function editAttributes(attr: Attribute){
  if(listAttribute.includes(attr)){
    listAttribute = listAttribute.filter(item => item !== attr);
  } else {
    listAttribute.push(attr);
  }
}
/*-----------Attribute hinzufügen oder löschen-----------*/

const instanzen = ref<Instanz[]>([])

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
        <tr v-for="instanz in instanzen" :key="instanz.person.value">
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
</CardBaseWidget>
</template>

