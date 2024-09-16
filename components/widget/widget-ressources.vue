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
