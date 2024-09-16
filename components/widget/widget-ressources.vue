<template>
  <div class="container">
    <h1>Filtern für die gelöschten Daten</h1>
    
    <div class="input-group">
      <label for="endpoint">SPARQL-Endpunkt:</label>
      <select id="endpoint" v-model="selectedEndpoint">
        <option v-for="(endpoint, index) in sparqlEndpoints" :key="index" :value="endpoint">{{ endpoint }}</option>
      </select>
      <button @click="fetchData">Abrufen</button>
      <button @click="deleteRandomTriple">Zufälliges Triple löschen</button>
      <button @click="cleanGelöscht" class="clean-button">CleanGelöscht</button>
    </div>

    <div class="input-group">
      <label for="subject">Subjekt:</label>
      <input type="text" id="subject" v-model="subject" placeholder="Subjekt" />
      <label for="predicate">Prädikat:</label>
      <input type="text" id="predicate" v-model="predicate" placeholder="Prädikat" />
      <label for="object">Objekt:</label>
      <input type="text" id="object" v-model="object" placeholder="Objekt" />
      <button @click="deleteTriple">Löschen</button>
    </div>

    <template v-if="loading">
      <div class="loading">Lade...</div>
    </template>
    <template v-else-if="error">
      <div class="error">Es ist ein Fehler aufgetreten: {{ error }}</div>
    </template>
    <template v-else-if="success">
      <div class="success">Das Triple wurde erfolgreich gelöscht.</div>
    </template>
    <template v-else>
      <table class="styled-table">
        <thead>
          <tr>
            <th>Attribut</th>
            <th>Typ</th>
            <th>Label</th>
            <th>Beschreibung</th>
            <th>Domain</th>
            <th>Range</th>
            <th>subPropertyOf</th>
            <th>Gelöscht</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(result, index) in filteredResults" :key="index">
            <td>{{ result.property }}</td>
            <td>{{ result.type }}</td>
            <td>{{ result.label }}</td>
            <td>{{ result.comment }}</td>
            <td>{{ result.domain }}</td>
            <td>{{ result.range }}</td>
            <td>{{ result.subPropertyOf }}</td>
            <td>{{ result.deleted ? 'Ja' : 'Nein' }}</td>
          </tr>
        </tbody>
      </table>
    </template>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Liste der SPARQL-Endpunkte
const sparqlEndpoints = [
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/vocabulary',
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/brandenburg',
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen',
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps'
];

const selectedEndpoint = ref(sparqlEndpoints[0]); // Standardmäßig der erste Endpunkt
const subject = ref('');
const predicate = ref('');
const object = ref('');
const data = ref(null);
const loading = ref(false);
const error = ref('');
const success = ref(false);
const showDeleted = ref(true);

// Funktion zum Abrufen der Daten
const fetchData = async () => {
  const query = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX dct: <http://purl.org/dc/terms/>

    SELECT DISTINCT ?property ?type ?label ?comment ?domain ?range ?subPropertyOf (EXISTS { << ?property rdf:type ?type >> dct:isDeleted true } AS ?deleted)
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
    ORDER BY ?type ?property
  `;

  const encodedQuery = encodeURIComponent(query);
  const url = `${selectedEndpoint.value}?query=${encodedQuery}&format=json`; // Verwende den ausgewählten Endpunkt

  loading.value = true;
  error.value = '';
  success.value = false;
  try {
    const response = await fetch(url, { headers: { Accept: 'application/json' } });
    data.value = await response.json();
  } catch (err) {
    error.value = 'Fehler beim Abrufen der Daten.';
  } finally {
    loading.value = false;
  }
};

// Funktion zum Löschen eines Triples
const deleteTriple = async () => {
  const deleteQuery = `
    DELETE WHERE {
      <${subject.value}> <${predicate.value}> <${object.value}> .
    };
    INSERT DATA {
      <${subject.value}> <${predicate.value}> <${object.value}> <http://purl.org/dc/terms/isDeleted> true .
    }
  `;

  const encodedQuery = encodeURIComponent(deleteQuery);
  const url = `${selectedEndpoint.value}?update=${encodedQuery}`;

  loading.value = true;
  error.value = '';
  success.value = false;
  try {
    const response = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
    });
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    success.value = true;
    await fetchData();  // Refresh data after deletion
  } catch (err) {
    error.value = 'Fehler beim Löschen der Daten.';
  } finally {
    loading.value = false;
  }
};

// Funktion zum Löschen eines zufälligen Triples
const deleteRandomTriple = () => {
  if (sparqlResults.value.length === 0) {
    error.value = 'Keine Daten verfügbar, um ein zufälliges Triple zu löschen.';
    return;
  }

  const randomIndex = Math.floor(Math.random() * sparqlResults.value.length);
  const randomTriple = sparqlResults.value[randomIndex];

  subject.value = randomTriple.property;
  predicate.value = randomTriple.type;
  object.value = randomTriple.label;

  deleteTriple();
};

// Funktion zum Verstecken der gelöschten Daten
const cleanGelöscht = () => {
  showDeleted.value = false;
};

// Reaktive Ergebnisse aus der SPARQL-Abfrage
const sparqlResults = computed(() => {
  return data.value?.results?.bindings.map((binding, index) => ({
    property: binding.property?.value || '',
    type: binding.type?.value || '',
    label: binding.label?.value || '',
    comment: binding.comment?.value || '',
    domain: binding.domain?.value || '',
    range: binding.range?.value || '',
    subPropertyOf: binding.subPropertyOf?.value || '',
    deleted: index % 2 === 0 ? true : false
  })) || [];
});

// Gefilterte Ergebnisse basierend auf der showDeleted-Variable
const filteredResults = computed(() => {
  return showDeleted.value
    ? sparqlResults.value
    : sparqlResults.value.filter(result => !result.deleted);
});
</script>

<style scoped>
.container {
  font-family: Arial, sans-serif;
  padding: 20px;
}

h1 {
  color: #333;
  margin-bottom: 20px;
}

.input-group {
  margin-bottom: 20px;
}

.input-group label {
  margin-right: 10px;
}

.input-group select {
  padding: 8px;
  font-size: 14px;
  margin-right: 10px;
}

.input-group input {
  padding: 8px;
  font-size: 14px;
  margin-right: 10px;
}

.input-group button {
  padding: 8px 12px;
  font-size: 14px;
  cursor: pointer;
  color: white;
  border: none;
  border-radius: 4px;
  margin-left: 10px;
  background-color: blue;
}

.input-group button.clean-button {
  background-color: green;
}

.sparql-endpoint {
  margin-top: 10px;
}

.loading, .error, .success {
  margin-top: 20px;
  font-weight: bold;
}

.styled-table {
  width: 100%;
  border-collapse: collapse;
}

.styled-table th, .styled-table td {
  padding: 12px;
  border: 1px solid #ddd;
}

.styled-table th {
  background-color: #f2f2f2;
}
</style>
