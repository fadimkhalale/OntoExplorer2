<template>
  <div>
    <h2 v-if="!isSubTable" >Eigentschaften von '{{ label }}'</h2>
    <h2 v-else>Eigentschaften von '{{ currentResource.split('/').pop() }}'</h2>

    <!-- Button zum Zurückkehren zur ursprünglichen Tabelle, falls in der Untertabelle -->
    <button v-if="isSubTable" @click="backToOriginalTable" class="back-button">Zurück zur ursprünglichen Tabelle</button>

    <table class="styled-table">
      <thead>
      <tr>
        <th>Attribute</th>
        <th>Daten</th>
      </tr>
      </thead>
      <tbody>
      <tr v-for="item in items" :key="item.predicate">
        <td>{{ extractLabel(item.predicate) }}</td>
        <td>
          <!-- Spezielle Behandlung für "type", nur den Teil nach "#" anzeigen -->
          <span v-if="item.predicate.includes('type')">
              {{ item.object.split('#').pop() }}
            </span>
          <!-- Behandlung von "derivedFrom", nur den Teil nach dem letzten "/" anzeigen -->
          <span v-else-if="item.predicate.includes('derivedFrom')">
              {{ item.object.split('/').pop() }}
            </span>
          <!-- Hyperlink für spezielle Prädikate wie "hatLebensabschnitt" -->
          <a v-else-if="isLink(item.predicate)" href="#" @click.prevent="executeQuery(item.object)">
            {{ item.object.split('/').pop() }}
          </a>
          <!-- Andernfalls normalen Text anzeigen -->
          <span v-else>
              {{ item.object }}
            </span>
        </td>
      </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  props: ['label'],
  data() {
    return {
      items: [],                   // Daten für die Tabelle
      isSubTable: false,            // Zustand, ob wir in der Untertabelle sind oder nicht
      currentResource: '',          // Aktuelle Ressource in der Untertabelle
      originalItems: [],            // Ursprüngliche Tabelle zwischenspeichern
      endpoints: [
        'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql',
        'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql',
        'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/brandenburg/sparql'
      ]
    };
  },
  watch: {
    label: 'fetchPredicateObjects'
  },
  methods: {
    extractLabel(url) {
      if (url.includes('#')) {
        return url.split('#').pop();  // Gibt den Teil nach dem '#' zurück
      }
      return url;
    },
    isLink(predicate) {
      // Überprüfen, ob es einer der speziellen Prädikate ist, die einen Hyperlink erfordern
      return predicate.includes('hatOrt') || predicate.includes('hatLebensabschnitt') || predicate.includes('zugeordneteKirchengemeinde');
    },
    async fetchPredicateObjects() {
      this.items = [];
      this.isSubTable = false;  // Setzt den Zustand auf die ursprüngliche Tabelle
      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ?Predicate ?Object WHERE {
          ?Resource rdfs:label "${this.label}" .
          ?Resource ?Predicate ?Object .
        }
      `;
      for (const endpoint of this.endpoints) {
        try {
          const response = await axios.get(endpoint, {
            params: { query, format: 'json' }
          });
          const bindings = response.data.results.bindings;
          bindings.forEach(binding => {
            this.items.push({
              predicate: binding.Predicate.value,  // Speichern des vollständigen Links
              object: binding.Object.value         // Speichern des vollständigen Links
            });
          });
          this.originalItems = [...this.items];  // Speichere die ursprünglichen Daten
        } catch (error) {
          console.error(`Error fetching from ${endpoint}:`, error);
        }
      }
    },
    async executeQuery(resourceUrl) {
      console.log("Executing query for:", resourceUrl); // Debugging-Log, um sicherzustellen, dass die Methode aufgerufen wird
      this.items = []; // Leert die aktuellen Items vor der neuen Query
      this.isSubTable = true; // Setzt den Zustand, dass wir jetzt in der Untertabelle sind
      this.currentResource = resourceUrl;  // Speichere die aktuelle Ressource

      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX mpbv: <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#>
        SELECT ?property ?value WHERE {
          <${resourceUrl}> ?property ?value .
        }
      `;
      for (const endpoint of this.endpoints) {
        try {
          const response = await axios.get(endpoint, {
            params: { query, format: 'json' }
          });
          const bindings = response.data.results.bindings;
          bindings.forEach(binding => {
            this.items.push({
              predicate: binding.property.value,
              object: binding.value.value
            });
          });
        } catch (error) {
          console.error(`Error fetching from ${endpoint}:`, error);
        }
      }
    },
    backToOriginalTable() {
      this.items = [...this.originalItems];  // Wiederherstellen der ursprünglichen Items
      this.isSubTable = false;  // Zurück zur ursprünglichen Tabelle
      this.currentResource = '';  // Lösche die aktuelle Ressource
    }
  },
  mounted() {
    this.fetchPredicateObjects();  // Initiale Abfrage, wenn die Komponente geladen wird
  }
};
</script>

<style scoped>
.styled-table {
  width: 100%;
  background-color: #f8f4f4;
  color: black;
  /* Für runde Ecken */
  border: 6px solid #90ccc4;
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 6px;
}

.styled-table th, .styled-table td {
  padding: 8px;
  text-align: left;
}

.styled-table th {
  background-color: #90ccc4;
  font-weight: bold;
}

.styled-table tr:nth-child(even) {
  background-color: #E1E5E3;
}

.styled-table tr:hover {
  background-color: #cbcbcb;
}

.back-button {
  margin-bottom: 20px;
  padding: 10px 20px;
  background-color: #90ccc4;
  border: none;
  color: white;
  cursor: pointer;
}

.back-button:hover {
  background-color: #6aa89b;
}
</style>