<script setup lang="ts">
import { ref } from 'vue';
import { NInput, NButton, NCard, NSelect } from 'naive-ui';

// Text Filter
const filterText = ref('');

// Dropdown Filter -> Hier dann Möglichkeit der Auswahl nach was gefiltert wird
const options = ref<{ label: string; value: string }[]>([
  {label: "Nichts ausgewählt", value:""}
]);

// Ausgewählte Option
const selectedOption = ref<string | null>(null);

// Funktion, um die SPARQL-Abfrage auszuführen und die Optionen zu laden
const optionenLaden = async () => {
  try {
    const endpointUrl = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql'; //Noch starrer Endpunkt

    //Query für alle möglichen Attribute der derzeit starren Instanz Pfarrer-in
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

    // Umwandeln der SPARQL-Ergebnisse in Optionen zum Auswählen
    const results = data.results.bindings.map((binding: any) => ({
      label: binding.p.value.split('#').pop() || binding.p.value,
      value: binding.p.value
    }));

    // Hinzufügen der Standardoption zu den geladenen Optionen
    options.value = [{ label: 'Nichts ausgewählt', value: '' }, ...results];} 
    catch (error) {
    console.error('Fehler beim Laden der Optionen:', error);
  }
};

// Filter anwenden
const filterAnwenden = () => {
  console.log('Filter angewendet:', filterText.value, selectedOption.value);
};
</script>

<template>
  <n-card title="Filter" style="width: 20vw;">
    <n-input v-model="filterText" placeholder="Filter eingeben" />
    <n-select v-model="selectedOption" :options="options" placeholder="Bitte auswählen"
      style="margin-top: 16px; width: 100%;" />
    <n-button @click="optionenLaden" style="margin-top: 16px; width: 100%">Optionen laden</n-button>
    <n-button @click="filterAnwenden" style="margin-top: 16px; width: 100%">Filter anwenden</n-button>
  </n-card>
</template>

<style scoped>

</style>
