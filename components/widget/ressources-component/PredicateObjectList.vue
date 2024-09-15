<template>
  <div>
    <!-- Titel abhaengig davon, ob wir uns in der Untertabelle befinden -->
    <h2 v-if="!isSubTable">Eigenschaften von '{{ label }}'</h2>
    <h2 v-else>Eigenschaften von '{{ currentResourceLabel }}'</h2>

    <!-- Pfeil-Icon zum Zurueckkehren zur vorherigen Tabelle, falls in der Untertabelle -->
    <span v-if="previousTables.length > 0" @click="backToPreviousTable" class="back-button">
      <!-- Inline-SVG fuer den Pfeil -->
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-arrow-left">
        <line x1="19" y1="12" x2="5" y2="12"></line>
        <polyline points="12 19 5 12 12 5"></polyline>
      </svg>
    </span>

    <!-- Tabelle mit den Attributen und Daten -->
    <table class="styled-table">
      <thead>
      <tr>
        <th>Attribute</th>
        <th>Daten</th>
      </tr>
      </thead>
      <tbody>
      <tr v-for="(item, index) in items" :key="index">
        <!-- Attribut nur beim ersten Vorkommen anzeigen -->
        <td v-if="isFirstOccurrence(item.predicate, index)">
          {{ extractLabel(item.predicate) }}
        </td>
        <td v-else></td>
        <!-- Daten fuer jedes Vorkommen anzeigen -->
        <td>
          <!-- Link anzeigen, wenn der Predicate modifiziert ist -->
          <a v-if="isModifiedLink(item.predicate)" href="#" @click.prevent="executeQuery(item.originalObject)">
            {{ item.object }}  <!-- Zeigt das abgerufene Label anstelle der URL -->
          </a>
          <!-- Fuer Typen und Ursprung die Werte entsprechend formatieren -->
          <span v-else-if="item.predicate.includes('type')">
              {{ item.object.split('#').pop() }}
            </span>
          <span v-else-if="item.predicate.includes('derivedFrom')">
              {{ item.object.split('/').pop() }}
            </span>
          <!-- Fuer hatLebensabschnitt das Label anzeigen und einen Hyperlink zur Untertabelle hinzufuegen -->
          <a v-else-if="item.predicate.includes('hatLebensabschnitt')" href="#" @click.prevent="executeQuery(item.originalObject)">
            {{ item.label || item.object.split('/').pop() }}
          </a>
          <!-- Fuer Links entsprechend formatieren -->
          <a v-else-if="isLink(item.predicate)" href="#" @click.prevent="executeQuery(item.object)">
            {{ item.object.split('/').pop() }}
          </a>
          <!-- Fuer andere Daten anzeigen -->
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
      items: [],                   // Daten fuer die Tabelle
      isSubTable: false,          // Zustand, ob wir uns in der Untertabelle befinden
      currentResource: '',        // Aktuelle Ressource in der Untertabelle
      currentResourceLabel: '',   // Label der aktuellen Ressource
      originalItems: [],          // Urspruengliche Tabelle speichern
      previousTables: [],         // Verlauf der vorherigen Tabellen
      endpoints: [
        'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/kps/sparql',
        'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql',
        'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/brandenburg/sparql'
      ]
    };
  },
  watch: {
    label: 'fetchPredicateObjects'  // Ruft die Methode fetchPredicateObjects auf, wenn das Label aendert
  },
  methods: {
    extractLabel(url) {
      // Extrahiert den Teil nach dem '#' in der URL
      if (url.includes('#')) {
        return url.split('#').pop();
      }
      return url;
    },
    isLink(predicate) {
      // ueberprueft, ob der Predicate fuer Links vom Typ 'hatLebensabschnitt' ist
      return predicate.includes('hatLebensabschnitt');
    },
    isModifiedLink(predicate) {
      // ueberprueft, ob der Predicate modifiziert ist (fuer 'hatOrt' und 'zugeordneteKirchengemeinde')
      return predicate.includes('hatOrt') || predicate.includes('zugeordneteKirchengemeinde');
    },
    isFirstOccurrence(predicate, index) {
      // Prueft, ob das Attribut bereits angezeigt wurde (nur fuer 'hatLebensabschnitt')
      const previousItems = this.items.slice(0, index);
      return !previousItems.some(item => item.predicate === predicate);
    },
    async fetchLabel(resourceUrl) {
      // Abfrage, um das zugehoerige Label fuer eine Ressource zu erhalten
      const query = `
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT ?label WHERE {
          <${resourceUrl}> rdfs:label ?label .
        }
      `;
      for (const endpoint of this.endpoints) {
        try {
          const response = await axios.get(endpoint, {
            params: { query, format: 'json' }
          });
          const bindings = response.data.results.bindings;
          if (bindings.length > 0) {
            return bindings[0].label.value;
          }
        } catch (error) {
          console.error(`Fehler beim Abrufen des Labels von ${endpoint}:`, error);
        }
      }
      return resourceUrl; // Fallback, wenn kein Label gefunden wird
    },
    async fetchPredicateObjects() {
      // Abfrage, um die Predicate-Objekte fuer das aktuelle Label zu erhalten
      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
        SELECT DISTINCT ?Predicate ?Object WHERE {
          ?Resource rdfs:label "${this.label}" .
          ?Resource ?Predicate ?Object .
        }
      `;

      // Alle Endpoints parallel abfragen
      const fetches = this.endpoints.map(endpoint =>
          axios.get(endpoint, { params: { query, format: 'json' } })
      );

      try {
        const responses = await Promise.all(fetches);
        const allBindings = responses.flatMap(response => response.data.results.bindings);

        this.items = await Promise.all(allBindings.map(async binding => {
          let objectValue = binding.Object.value;
          let label = '';

          // Label fuer 'hatOrt' und 'zugeordneteKirchengemeinde' abrufen
          if (this.isModifiedLink(binding.Predicate.value)) {
            objectValue = await this.fetchLabel(objectValue);
          }

          // Label fuer 'hatLebensabschnitt' abrufen
          if (binding.Predicate.value.includes('hatLebensabschnitt')) {
            label = await this.fetchLabel(objectValue);
          }

          return {
            predicate: binding.Predicate.value,  // Speichern des vollstaendigen Links
            object: objectValue,                 // Speichern des Labels oder des vollstaendigen Objekts
            originalObject: binding.Object.value, // Original-URL speichern fuer Links
            label: label // Label fuer 'hatLebensabschnitt' speichern
          };
        }));

        this.originalItems = [...this.items];  // Urspruengliche Daten speichern
      } catch (error) {
        console.error('Fehler beim Abrufen der Predicate-Objekte:', error);
      }
    },
    async executeQuery(resourceUrl) {
      // Fuehrt eine Abfrage fuer die angegebene Ressource aus
      console.log("Fuehre Abfrage aus fuer:", resourceUrl);

      // Speichern des aktuellen Zustands der Tabelle
      this.previousTables.push({
        items: [...this.items],
        label: this.currentResourceLabel,
        resource: this.currentResource
      });

      this.items = []; // Leeren der aktuellen Items vor der neuen Abfrage
      this.isSubTable = true; // Setzt den Zustand auf Untertabelle
      this.currentResource = resourceUrl;  // Speichern der aktuellen Ressource

      // Label fuer die aktuelle Ressource abrufen
      this.currentResourceLabel = await this.fetchLabel(resourceUrl);

      const query = `
        PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX mpbv: <http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#>
        SELECT ?property ?value WHERE {
          <${resourceUrl}> ?property ?value .
        }
      `;

      // Daten von allen Endpoints parallel abfragen
      const fetches = this.endpoints.map(endpoint =>
          axios.get(endpoint, {params: {query, format: 'json'}})
      );

      try {
        const responses = await Promise.all(fetches);
        const allBindings = responses.flatMap(response => response.data.results.bindings);

        this.items = await Promise.all(allBindings.map(async binding => {
          let value = binding.value.value;

          // Label abrufen, wenn der Predicate einen Hyperlink benoetigt
          if (this.isModifiedLink(binding.property.value)) {
            value = await this.fetchLabel(binding.value.value);
          }

          return {
            predicate: binding.property.value,
            object: value,
            originalObject: binding.value.value // Original-URL speichern fuer Links
          };
        }));
      } catch (error) {
        console.error('Fehler beim Abrufen der Abfrageergebnisse:', error);
      }
    },
    backToPreviousTable() {
      // Hole den letzten gespeicherten Zustand
      const previousTable = this.previousTables.pop();
      if (previousTable) {
        this.items = previousTable.items;
        this.currentResourceLabel = previousTable.label;
        this.currentResource = previousTable.resource;
        this.isSubTable = this.previousTables.length > 0;
      }
    }
  },
  mounted() {
    // Fuehrt die anfaengliche Abfrage aus, wenn die Komponente geladen wird
    this.fetchPredicateObjects();
  }
};
</script>

<style scoped>
.styled-table {
  width: 100%;
  background-color: #f8f4f4;
  color: black;
  /* Fuer runde Ecken */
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
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background-color: #c4e4e4;
  border-radius: 50%;
  cursor: pointer;
  margin-bottom: 20px;
  transition: background-color 0.3s;
}

.back-button:hover {
  background-color: #90ccc4;
}

.back-button svg {
  width: 20px;
  height: 20px;
  stroke: #333;
}

</style>
