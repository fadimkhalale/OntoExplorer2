<script setup lang="ts">
import { ref, watch } from 'vue';
import { NInput, NButton, NCard, NSelect } from 'naive-ui';

// Text Filter
const filterText = ref('');

// Dropdown Filter -> Hier dann Möglichkeit der Auswahl nach was gefiltert wird
const options = ref<{ label: string; value: string }[]>([
  { label: 'Nichts ausgewählt', value: '' } // Standardoption hinzufügen
]);

// Ausgewählte Option
const selectedOption = ref<string | null>(null);

// Ergebnisse
const results = ref<any[]>([]);

// Funktion, um die SPARQL-Abfrage auszuführen und die Optionen zu laden
const loadOptions = async () => {
  try {
    const endpointUrl = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql'; // Ersetze dies durch die URL deines SPARQL-Endpunkts
    const query = `
      PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
      PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
      SELECT DISTINCT ?p WHERE {
        ?instance a <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in>;
        ?p ?o
      }
    `;
    const encodedQuery = encodeURIComponent(query);
    const response = await fetch(`${endpointUrl}?query=${encodedQuery}&format=json`, {
      headers: {
        'Accept': 'application/json'
      }
    });
    const data = await response.json();

    // Umwandeln der SPARQL-Ergebnisse in Optionen mit bereinigten Labels
    const fetchedOptions = data.results.bindings.map((binding: any) => ({
      label: binding.p.value.split('#').pop() || binding.p.value,
      value: binding.p.value
    }));

    // Hinzufügen der Standardoption zu den geladenen Optionen
    options.value = [{ label: 'Nichts ausgewählt', value: '' }, ...fetchedOptions];
  } catch (error) {
    console.error('Fehler beim Laden der Optionen:', error);
  }
};

// Filter anwenden
const filterAnwenden = () => {
  console.log("Kein Filter implementiert")
};

// Initiales Laden der ausgewählten Optionen (Für debugging, muss am Ende wahrscheinlich raus)
loadOptions();

</script>

<template>
  <n-card title="Filter">
    <n-input v-model="filterText" placeholder="Filter eingeben" />
    <n-select v-model:value="selectedOption" :options="options" placeholder="Bitte auswählen"
      style="margin-top: 16px; width: 100%;" />
    <n-button @click="loadOptions" style="margin-top: 16px; width: 100%">Optionen laden</n-button>
    <n-button @click="filterAnwenden" style="margin-top: 16px; width: 100%">Filter anwenden</n-button>
  </n-card>
</template>

<style scoped></style>
