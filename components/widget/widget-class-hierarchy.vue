<script lang="ts">
import { defineComponent, ref, onMounted } from 'vue'
import type { TreeOption } from 'naive-ui'
import { useMessage } from 'naive-ui'

// Liste der SPARQL-Endpunkte
const sparqlEndpoints = [
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/vocabulary/sparql'
];

// Funktion, um SPARQL-Daten für die Hauptelemente von einem Endpunkt zu laden
async function fetchSparqlDataFromEndpoint(sparqlEndpoint: string) {
  const query = `
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT DISTINCT ?element
    WHERE {
      ?element ?predicate ?object .
      
      MINUS {
        ?element rdfs:subClassOf ?anotherClass .
        ?element a ?anotherType .
      }

      # Filter, um nur Elemente zu behalten, die nicht mit einem Kleinbuchstaben beginnen
      FILTER(!REGEX(STR(SUBSTR(STR(?element), STRLEN("http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#") + 1, 1)), "^[a-z]"))
      
      # Filter, um leere Elemente auszuschließen
      FILTER(STRLEN(STR(?element)) > STRLEN("http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#"))
    }
  `;

  try {
    const response = await fetch(sparqlEndpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/sparql-query',
        'Accept': 'application/sparql-results+json',
      },
      body: query,
    });

    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    const data = await response.json();

    // Verarbeitung der SPARQL-Daten in ein TreeOption-Format
    return data.results.bindings.map((binding: any) => ({
      label: binding.element.value.split('#')[1], // Der letzte Teil des URIs wird als Label verwendet
      key: binding.element.value, // Verwende den vollständigen URI als Schlüssel
      isLeaf: false
    }));
  } catch (error) {
    console.error(`SPARQL-Anfrage an ${sparqlEndpoint} fehlgeschlagen:`, error);
    return []; // Leere Liste zurückgeben, wenn die Abfrage fehlschlägt
  }
}

// Funktion, um SPARQL-Daten für die Hauptelemente von allen Endpunkten zu laden
async function fetchSparqlData() {
  const allResults: TreeOption[] = [];
  
  // Iteriere über die Endpunkte und füge die Ergebnisse zur Gesamtliste hinzu
  for (const endpoint of sparqlEndpoints) {
    const results = await fetchSparqlDataFromEndpoint(endpoint);
    allResults.push(...results);
  }

  return allResults;
}

// Funktion, um SPARQL-Daten für die Unterklassen dynamisch nachzuladen und zu prüfen, ob sie Blätter sind
async function fetchSparqlData_ausklappen(ueberklasseURI: string) {
  const sparqlEndpoint = 'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/vocabulary/sparql'; // Der SPARQL-Endpunkt

  const query = `
    PREFIX http: <http://www.w3.org/2011/http#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

    SELECT DISTINCT ?class 
           (SAMPLE(?cLabel) AS ?classLabel)
           (COUNT(?subClass) AS ?subClassCount)  # Zählt die Anzahl der Unterklassen
    WHERE { 
      ?class rdfs:subClassOf <${ueberklasseURI}> .
      OPTIONAL {
        ?class rdfs:label ?cLabel
      }
      OPTIONAL {
        ?subClass rdfs:subClassOf ?class  # Überprüft, ob eine Unterklasse existiert
      }
    } 
    GROUP BY ?class ?classLabel
  `;

  try {
    const response = await fetch(sparqlEndpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/sparql-query',
        'Accept': 'application/sparql-results+json',
      },
      body: query,
    });

    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    const data = await response.json();

    // Verarbeitung der SPARQL-Daten in ein TreeOption-Format
    return data.results.bindings.map((binding: any) => ({
      label: binding.classLabel?.value || binding.class.value.split('#')[1], // Verwende das Label, wenn verfügbar
      key: binding.class.value, // Verwende den vollständigen URI als Schlüssel
      isLeaf: binding.subClassCount.value === "0"  // Ist ein Blatt, wenn es keine Unterklassen hat
    })); 
  } catch (error) {
    console.error('SPARQL-Anfrage fehlgeschlagen:', error);
    throw error;
  }
}

export default defineComponent({
  setup() {
    const message = useMessage();
    const expandedKeysRef = ref<string[]>([])
    const dataRef = ref<TreeOption[]>([])

    // createData wird dynamisch durch fetchSparqlData initialisiert
    async function createData() {
      try {
        const sparqlData = await fetchSparqlData();
        dataRef.value = sparqlData;
        console.log('SPARQL-Anfrage erfolgreich');
        message.success('Daten erfolgreich geladen!');
      } catch (error) {
        message.error('Fehler beim Laden der Daten.');
      }
    }

    // handleLoad Funktion, um Unterklassen dynamisch zu laden, wenn ein Knoten ausgeklappt wird
    async function handleLoad(node: TreeOption) {
      // Verhindere doppelte Ladeversuche
      if (node.children) {
        return; // Bereits geladen
      }

      try {
        const subClasses = await fetchSparqlData_ausklappen(node.key); // Nutze den Knoten-URI (key) als übergeordnete Klasse
        if (subClasses.length === 0) {
          node.isLeaf = true; // Wenn keine Unterklassen vorhanden sind, setze den Knoten als Blatt
        } else {
          node.children = subClasses; // Füge die Unterklassen als Kinder hinzu
        }
        message.success(`Unterklassen für ${node.label} erfolgreich geladen!`);
      } catch (error) {
        message.error(`Fehler beim Laden der Unterklassen für ${node.label}.`);
      }
    }

    // Wird beim Mounten der Komponente ausgeführt
    onMounted(() => {
      createData();
    })

    function handleExpandedKeysChange(expandedKeys: string[]) {
      expandedKeysRef.value = expandedKeys
    }

    return {
      data: dataRef,
      expandedKeys: expandedKeysRef,
      handleExpandedKeysChange,
      handleLoad
    }
  }
})
</script>

<template>
  <CardBaseWidget title="Klassenhierarchie">
    <n-space vertical style="max-height: 500px; overflow-y: auto;">
      <n-tree
        block-line
        draggable
        :data="data"
        :expanded-keys="expandedKeys"
        :on-load="handleLoad"
        @update:expanded-keys="handleExpandedKeysChange"
      />
    </n-space>
  </CardBaseWidget>
</template>
