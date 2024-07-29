<script setup lang="ts">
import { ref } from 'vue';
import { NInput, NButton, NCard, NSelect } from 'naive-ui';

// Text Filter
const filterText = ref('');

// Dropdown Filter -> Hier dann Möglichkeit der Auswahl nach was gefiltert wird
const options = ref<{ label: string; value: string }[]>([
  { label: 'Nichts ausgewählt', value: '' } // Standardoption hinzufügen
]);

// Ausgewählte Option
const selectedOption = ref<string | null>(null);

// Endpoint und Instance, derzeit statisch, nur ein Endpunkt, eine Instanz fest ausgewählt
const endpointUrl: String = "https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql";
const instance: String = "http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#Pfarrer-in";


// Funktion, um die SPARQL-Abfrage auszuführen und die Filteroptionen zu laden
const loadOptions = async () => {
  try {
    // Query zum Laden der Attribute einer Instanz
    const optionLoadQuery = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT DISTINCT ?p WHERE {
      ?instance a <${instance}>;
      ?p ?o
    }
    `
    const encodedQuery = encodeURIComponent(optionLoadQuery);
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

    console.log("Filterattribute wurden erfolgreich geladen!");

  } catch (error) {
    console.error('Fehler beim Laden der Optionen:', error);
  }
};

// Filter anwenden
// Nimmt die derzeit starre Instanz, den eingegebeben Filter Text und das ausgewählte Attribut
// Sucht dann Anhand dessen nach dem Suchtext im Attribut über den Instanzen 
const filterAnwenden = async () => {
  try {
    // Query zum Filtern über ausgewählte Instanz und ausgewähltes Attribut mit eingegebenen Text 
    // TODO wenn Text leer oder wenn nur Text, kein Attribut
    const filterQuery = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

    SELECT ?subject ?predicate ?object
    WHERE {
        ?subject ?predicate ?object .
        ?subject rdf:type <${instance}> .
        FILTER (?predicate = <${selectedOption.value}> && CONTAINS(LCASE(STR(?object)), LCASE("${filterText.value}")))
        }
    `;
    console.log("Es wird gesucht über Instanz: " + instance + " über Attribut: " + selectedOption.value + " über Eingabe: " + filterText.value);
    console.log("Die Query lautet: \n" + filterQuery)
    const encodedQuery = encodeURIComponent(filterQuery);
    const response = await fetch(`${endpointUrl}?query=${encodedQuery}&format=json`, {
      headers: {
        'Accept': 'application/json'
      }
    });
    const data = await response.json();

    // Ausgabe der Ergebnisse in der Konsole
    console.log("Suchergebnisse:", data.results.bindings);

  } catch (error) {
    console.error('Fehler bei der Ausführung der SPARQL-Abfrage:', error);
  }
};

</script>

<template>
  <n-card title="Filter">
    <n-input v-model:value="filterText" placeholder="Filter eingeben" />
    <n-select v-model:value="selectedOption" :options="options" placeholder="Bitte auswählen"
      style="margin-top: 16px; width: 100%;" />
    <n-button @click="loadOptions" style="margin-top: 16px; width: 100%">Optionen laden</n-button>
    <n-button @click="filterAnwenden" style="margin-top: 16px; width: 100%">Filter anwenden</n-button>
  </n-card>
</template>

<style scoped></style>
