pn<template>
  <div class="container">
    <!-- Überschrift und Knöpfe in der Mitte der linken Seite -->
    <div class="title-container">
      <h1>Attribute</h1>
      
      <!-- Knöpfe zur Auswahl der Attribute -->
      <div class="button-container">
        <button v-for="(button, index) in buttons" 
                :key="index"
                @click="toggleButton(index)" 
                :class="['attribute-button', { active: button.isActive }]">
          {{ button.label }}
        </button>
      </div>
    </div>

    <!-- Tabelle mit den Attributen -->
    <div class="table-container">
      <template v-if="loading">
        <div class="loading">Lade...</div>
      </template>
      <template v-else-if="error">
        <div class="error">Fehler: {{ error }}</div>
      </template>
      <template v-else>
        <!-- Tabelle für jedes Attribut separat -->
        <div v-if="buttons[0].isActive && filteredResults.property.length">
          <h2>Attribute</h2>
          <table class="styled-table">
            <thead>
              <tr>
                <th>Attribut</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in filteredResults.property" :key="index">
                <td>{{ result.property }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="buttons[1].isActive && filteredResults.type.length">
          <h2>Typ</h2>
          <table class="styled-table">
            <thead>
              <tr>
                <th>Typ</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in filteredResults.type" :key="index">
                <td>{{ result.type }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="buttons[2].isActive && filteredResults.label.length">
          <h2>Label</h2>
          <table class="styled-table">
            <thead>
              <tr>
                <th>Label</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in filteredResults.label" :key="index">
                <td>{{ result.label }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="buttons[3].isActive && filteredResults.comment.length">
          <h2>Beschreibung</h2>
          <table class="styled-table">
            <thead>
              <tr>
                <th>Beschreibung</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in filteredResults.comment" :key="index">
                <td>{{ result.comment }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="buttons[4].isActive && filteredResults.domain.length">
          <h2>Domain</h2>
          <table class="styled-table">
            <thead>
              <tr>
                <th>Domain</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in filteredResults.domain" :key="index">
                <td>{{ result.domain }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="buttons[5].isActive && filteredResults.range.length">
          <h2>Range</h2>
          <table class="styled-table">
            <thead>
              <tr>
                <th>Range</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in filteredResults.range" :key="index">
                <td>{{ result.range }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div v-if="buttons[6].isActive && filteredResults.subPropertyOf.length">
          <h2>subPropertyOf</h2>
          <table class="styled-table">
            <thead>
              <tr>
                <th>subPropertyOf</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(result, index) in filteredResults.subPropertyOf" :key="index">
                <td>{{ result.subPropertyOf }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Keine Ergebnisse gefunden -->
        <div v-if="!filteredResults.length && activeIndex !== null">Keine Ergebnisse gefunden</div>
      </template>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

// SPARQL-Endpunkt für Abfragen
const sparqlEndpoint = ref('https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/vocabulary/');

// Definition der Knöpfe mit den gewünschten Beschriftungen
const buttons = ref<{ isActive: boolean, label: string }[]>([
  { isActive: false, label: 'Attribut' },
  { isActive: false, label: 'Typ' },
  { isActive: false, label: 'Label' },
  { isActive: false, label: 'Beschreibung' },
  { isActive: false, label: 'Domain' },
  { isActive: false, label: 'Range' },
  { isActive: false, label: 'subPropertyOf' },
]);

const data = ref(null);
const loading = ref(false);
const error = ref('');
const activeIndex = ref<number | null>(null);

// SPARQL Abfrage für die Daten
/*const fetchData = async (index: number) => {
  const query = `PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    SELECT DISTINCT ?property ?type ?label ?comment ?domain ?range ?subPropertyOf
    WHERE {
      {
        ?property rdf:type owl:ObjectProperty .
        BIND("ObjectProperty" AS ?type)
      }
      UNION
      {
        ?property rdf:type owl:DatatypeProperty .
        BIND("DatatypeProperty" AS ?type)
      }
      UNION
      {
        ?property rdf:type owl:AnnotationProperty .
        BIND("AnnotationProperty" AS ?type)
      }
      OPTIONAL { ?property rdfs:label ?label }
      OPTIONAL { ?property rdfs:comment ?comment }
      OPTIONAL { ?property rdfs:domain ?domain }
      OPTIONAL { ?property rdfs:range ?range }
      OPTIONAL { ?property rdfs:subPropertyOf ?subPropertyOf }
    }
    ORDER BY ?type ?property`;

  const encodedQuery = encodeURIComponent(query);
  const url = `${sparqlEndpoint.value}?query=${encodedQuery}&format=json`;

  loading.value = true;
  error.value = '';
  
  try {
    const response = await fetch(url, { headers: { Accept: 'application/json' } });
    data.value = await response.json();
    activeIndex.value = index;
  } catch (err) {
    error.value = 'Fehler beim Abrufen der Daten.';
  } finally {
    loading.value = false;
  }
};*/

// Ergebnisse der SPARQL Abfrage
const sparqlResults = computed(() => {
  if (!data.value) return [];
  return data.value.results.bindings.map(binding => ({
    property: binding.property?.value || '',
    type: binding.type?.value || '',
    label: binding.label?.value || '',
    comment: binding.comment?.value || '',
    domain: binding.domain?.value || '',
    range: binding.range?.value || '',
    subPropertyOf: binding.subPropertyOf?.value || ''
  }));
});

// Filtere die Ergebnisse nach dem aktiven Button
const filteredResults = computed(() => {
  const filtered = {
    property: [],
    type: [],
    label: [],
    comment: [],
    domain: [],
    range: [],
    subPropertyOf: []
  };

  if (activeIndex.value === null) return filtered;

  const activeLabel = buttons.value[activeIndex.value].label;

  // Fülle die Filterergebnisse basierend auf dem aktiven Label
  sparqlResults.value.forEach(result => {
    switch (activeLabel) {
      case 'Attribut':
        if (result.property) filtered.property.push(result);
        break;
      case 'Typ':
        if (result.type) filtered.type.push(result);
        break;
      case 'Label':
        if (result.label) filtered.label.push(result);
        break;
      case 'Beschreibung':
        if (result.comment) filtered.comment.push(result);
        break;
      case 'Domain':
        if (result.domain) filtered.domain.push(result);
        break;
      case 'Range':
        if (result.range) filtered.range.push(result);
        break;
      case 'subPropertyOf':
        if (result.subPropertyOf) filtered.subPropertyOf.push(result);
        break;
    }
  });

  return filtered;
});

// Umschalten der Buttons
function toggleButton(index: number) {
  buttons.value.forEach((button, idx) => {
    button.isActive = idx === index; // Nur den gewählten Button aktivieren
  });

  if (buttons.value[index].isActive) {
    fetchData(index);
  } else {
    activeIndex.value = null;  // Deaktiviert die Datenanzeige, wenn der Button ausgeschaltet wird
  }
}
</script>

<style scoped>
.container {
  display: flex;
  padding: 20px;
  min-height: 100vh; /* Damit der Container immer die volle Höhe des Viewports hat */
  position: relative;
}

.title-container {
  position: absolute;
  top: 50%;
  left: 20px; /* Abstand vom linken Rand */
  transform: translateY(-50%); /* Vertikal zentrieren */
  display: flex;
  flex-direction: column;
  align-items: center; /* Zentriert die Überschrift und Knöpfe horizontal */
  gap: 10px;
  padding: 20px;
  border: 3px solid #009879; /* Grüner Rahmen */
  border-radius: 10px; /* Abgerundete Ecken */
  background-color: #f9f9f9; /* Hintergrundfarbe für besseren Kontrast */
}

.button-container {
  display: flex;
  gap: 10px;
}

.attribute-button {
  padding: 10px;
  font-weight: bold;
  background-color: #ccc;
  border: 1px solid #999;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.attribute-button.active {
  background-color: #5c9894;
  color: white;
}

.table-container {
  display: flex;
  flex-direction: column;
  align-items: center; /* Zentriert die Tabelle horizontal */
  width: 100%;
  max-width: 1200px; /* Maximale Breite der Tabelle */
  margin: 0 auto; /* Zentriert die Tabelle horizontal im Container */
}

.styled-table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 20px;
}

.styled-table thead tr {
  background-color: #009879;
  color: #ffffff;
  text-align: left;
}

.styled-table th, .styled-table td {
  padding: 12px 15px;
  border: 1px solid #ddd;
}

.styled-table tbody tr {
  background-color: #f3f3f3;
}

.styled-table tbody tr:nth-child(even) {
  background-color: #e9e9e9;
}

.loading, .error {
  font-size: 16px;
  margin-top: 20px;
}
</style>
