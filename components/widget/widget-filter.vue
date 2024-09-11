<script setup lang="ts">
import { onMounted, ref, watch } from 'vue'
import { NButton, NCard, NInput, NSelect } from 'naive-ui'

// Text Filter
const filterText = ref('')

// Dropdown für Klassen -> Hier dann Möglichkeit der Auswahl nach was gefiltert wird
const classOptions = ref<{ label: string, value: string }[]>([
  { label: 'Bitte auswählen', value: '' }, // Standardoption hinzufügen
])

// Dropdown für Prädikate -> Hier dann Möglichkeit der Auswahl nach was gefiltert wird
const options = ref<{ label: string, value: string }[]>([
  { label: 'Nichts ausgewählt', value: '' }, // Standardoption hinzufügen
])

// Ausgewählte Klasse und Prädikat
const selectedClass = ref<string | null>(null)
const selectedOption = ref<string | null>(null)

// Endpoint URL
const endpointUrl: string = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql'

// Funktion, um die Klassen zu laden
async function loadClassOptions() {
  try {
    // SPARQL-Abfrage zum Abrufen aller Klassen
    const classLoadQuery = `
    SELECT DISTINCT ?class WHERE {
      ?instance a ?class .
    }`
    const encodedQuery = encodeURIComponent(classLoadQuery)
    const response = await fetch(`${endpointUrl}?query=${encodedQuery}&format=json`, {
      headers: {
        Accept: 'application/json',
      },
    })
    const data = await response.json()

    // SPARQL-Ergebnisse in Dropdown-Optionen umwandeln
    const fetchedClasses = data.results.bindings.map((binding: any) => ({
      label: binding.class.value.split('#').pop() || binding.class.value,
      value: binding.class.value,
    }))

    // Optionen setzen
    classOptions.value = [{ label: 'Bitte auswählen', value: '' }, ...fetchedClasses]
    console.log('Klassen wurden erfolgreich geladen!')
  }
  catch (error) {
    console.error('Fehler beim Laden der Klassen:', error)
  }
}

// Funktion, um die Prädikate für eine ausgewählte Klasse zu laden
async function loadOptions(selectedClass: string) {
  try {
    // Setze die ausgewählte Option zurück
    selectedOption.value = null

    // Query zum Laden der Prädikate einer ausgewählten Klasse
    const optionLoadQuery = `
    SELECT DISTINCT ?p WHERE {
      ?instance a <${selectedClass}>;
      ?p ?o
    }
    `
    const encodedQuery = encodeURIComponent(optionLoadQuery)
    const response = await fetch(`${endpointUrl}?query=${encodedQuery}&format=json`, {
      headers: {
        Accept: 'application/json',
      },
    })
    const data = await response.json()

    // Umwandeln der SPARQL-Ergebnisse in Dropdown-Optionen
    const fetchedOptions = data.results.bindings.map((binding: any) => ({
      label: binding.p.value.split('#').pop() || binding.p.value,
      value: binding.p.value,
    }))

    // Optionen setzen
    options.value = [{ label: 'Nichts ausgewählt', value: '' }, ...fetchedOptions]
    console.log('Prädikate wurden erfolgreich geladen!')
  }
  catch (error) {
    console.error('Fehler beim Laden der Prädikate:', error)
  }
}

// Funktion zum Anwenden des Filters
async function filterAnwenden() {
  try {
    if (!selectedClass.value || !selectedOption.value || !filterText.value) {
      console.error('Es fehlt eine Auswahl oder ein Textfilter')
      return
    }

    // SPARQL-Abfrage zum Filtern
    const filterQuery = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    
    SELECT ?subject ?predicate ?object
    WHERE {
        ?subject rdf:type <${selectedClass.value}> ;
            <${selectedOption.value}> ?object . 
        FILTER (CONTAINS(LCASE(STR(?object)), LCASE("${filterText.value}")))
        }
    `
    console.log(`Es wird gesucht über Klasse: ${selectedClass.value}, Attribut: ${selectedOption.value}, Filter: ${filterText.value}`)
    console.log(`Die Query lautet: \n${filterQuery}`)

    const encodedQuery = encodeURIComponent(filterQuery)
    const response = await fetch(`${endpointUrl}?query=${encodedQuery}&format=json`, {
      headers: {
        Accept: 'application/json',
      },
    })
    const data = await response.json()

    // Ausgabe der Ergebnisse in der Konsole
    console.log('Suchergebnisse:', data.results.bindings)
  }
  catch (error) {
    console.error('Fehler bei der Ausführung der SPARQL-Abfrage:', error)
  }
}

// Automatisches Laden der Klassen beim Laden der Seite
onMounted(() => {
  loadClassOptions()
})

// Watcher: Wenn eine Klasse ausgewählt wird, werden die Prädikate für diese Klasse geladen
watch(selectedClass, (newClass) => {
  if (newClass)
    loadOptions(newClass)
})
</script>

<template>
  <NCard title="Filter">
    <!-- Dropdown für die Auswahl der Klasse -->
    <NSelect
      v-model:value="selectedClass" :options="classOptions" placeholder="Klasse auswählen"
      style="margin-top: 16px; width: 100%;"
    />

    <!-- Dropdown für die Auswahl des Prädikats -->
    <NSelect
      v-model:value="selectedOption" :options="options" placeholder="Prädikat auswählen"
      style="margin-top: 16px; width: 100%;"
    />

    <!-- Textfeld für den Filter -->
    <NInput v-model:value="filterText" placeholder="Filter eingeben" style="margin-top: 16px; width: 100%;" />

    <!-- Buttons für die Aktion -->
    <NButton style="margin-top: 16px; width: 100%" @click="filterAnwenden">
      Filter anwenden
    </NButton>
  </NCard>
</template>

<style scoped></style>
