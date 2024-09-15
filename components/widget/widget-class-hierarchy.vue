<script lang="ts">
import { defineComponent, ref, onMounted } from 'vue'
import type { TreeOption } from 'naive-ui'
import { useMessage } from 'naive-ui'

// Liste der SPARQL-Endpunkte
const sparqlEndpoints = [
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/vocabulary/sparql', 
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/sachsen/sparql', 
  'https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/brandenburg/sparql'
];

// Funktion, um SPARQL-Daten für die Hauptelemente von einem Endpunkt zu laden
async function fetchSparqlDataFromEndpoint(sparqlEndpoint: string) {
  const query = `
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

    SELECT DISTINCT ?element (COUNT(?instance) AS ?instanceCount)
    WHERE {
      ?element ?predicate ?object .
      
      # Schließe Elemente aus, die Unterklassen sind oder Instanzen eines anderen Typs sind
      MINUS {
        ?element rdfs:subClassOf ?anotherClass .
        ?element a ?anotherType .
      }
      
      # Filter, um nur Elemente zu behalten, die nicht mit einem Kleinbuchstaben beginnen
      FILTER(REGEX(STR(SUBSTR(STR(?element), STRLEN("http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#") + 1, 1)), "^[A-Z]"))
      # Filter: Nur Elemente anzeigen, die nicht mit "mpbv:" beginnen
      FILTER(!STRSTARTS(STR(?element), "http://meta-pfarrerbuch.evangelische-archive.de/vocabulary#mpbv"))
      
      # Zähle die Anzahl der Instanzen der Klasse
      OPTIONAL { ?instance a ?element }
    }
    GROUP BY ?element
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
      label: `${binding.element.value.split('#')[1]} (${binding.instanceCount.value})`, // Zeige die Anzahl der Instanzen hinter dem Label an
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
async function fetchSparqlData_ausklappenFromEndpoint(sparqlEndpoint: string, ueberklasseURI: string) {
  const query = `
    PREFIX owl: <http://www.w3.org/2002/07/owl#>
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

    SELECT DISTINCT ?class (SAMPLE(?cLabel) AS ?classLabel) (COUNT(?subClass) AS ?subClassCount) (COUNT(?instance) AS ?instanceCount)
    WHERE { 
      ?class rdfs:subClassOf <${ueberklasseURI}> .
      OPTIONAL {
        ?class rdfs:label ?cLabel
      }
      OPTIONAL {
        ?subClass rdfs:subClassOf ?class  # Überprüft, ob eine Unterklasse existiert
      }
      OPTIONAL {
        ?instance a ?class  # Überprüft, ob Instanzen der Klasse existieren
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
      label: `${binding.classLabel?.value || binding.class.value.split('#')[1]} (${binding.subClassCount.value} Unterklassen, ${binding.instanceCount.value} Instanzen)`, // Zeige die Anzahl der Unterklassen und Instanzen an
      key: binding.class.value, // Verwende den vollständigen URI als Schlüssel
      isLeaf: binding.subClassCount.value === "0" && binding.instanceCount.value === "0"  // Ist ein Blatt, wenn es weder Unterklassen noch Instanzen hat
    }));
  } catch (error) {
    console.error('SPARQL-Anfrage fehlgeschlagen:', error);
    throw error;
  }
}


async function fetchSparqlData_getinstancecount(sparqlEndpoint: string, element_key: string) {
  const query = `
    PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX owl: <http://www.w3.org/2002/07/owl#>

    SELECT (COUNT(?instance) AS ?instanceCount)
    WHERE {
      ?instance rdf:type/rdfs:subClassOf* <${element_key}> .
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

    return data.results.bindings.map((binding: any) => ({
      instanceCount: binding.instanceCount.value
    }));
  } catch (error) {
    console.error('SPARQL-Anfrage fehlgeschlagen:', error);
    throw error;
  }
}

// Funktion, um SPARQL-Daten für die Unterklassen von allen Endpunkten zu laden
async function fetchSparqlData_ausklappen(ueberklasseURI: string) {
  const allResults: TreeOption[] = [];
  
  // Iteriere über die Endpunkte und füge die Ergebnisse zur Gesamtliste hinzu
  for (const endpoint of sparqlEndpoints) {
    const results = await fetchSparqlData_ausklappenFromEndpoint(endpoint, ueberklasseURI);
    allResults.push(...results);
  }

  return allResults;
}

// Funktion, um die Daten eines Knotens in der Konsole auszugeben
function logLeafData(node: TreeOption) {
  console.log("Leaf-Node ausgewählt:", node);
}

export default defineComponent({
  setup() {
    const message = useMessage();
    const expandedKeysRef = ref<string[]>([]);
    const dataRef = ref<TreeOption[]>([]);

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
      // Verwende Object.keys(), um die aufzählbaren Eigenschaften zu durchlaufen

      // Wenn es ein Leaf-Knoten ist, gib die Daten in der Konsole aus
      if (node.isLeaf) {
        logLeafData(node); // Logge die Leaf-Daten in der Konsole
        return;
      }

      try {
        const subClasses = await fetchSparqlData_ausklappen(node.key); // Nutze den Knoten-URI (key) als übergeordnete Klasse

        // Verwende for...of anstelle von for...in für Arrays
      for (const element of subClasses) {
        if (element.isLeaf) {
          var sum_instance = 0; 
          var ergebnis = 0;
          var result = await fetchSparqlData_getinstancecount(sparqlEndpoints[0], element.key);
          ergebnis = parseInt(result[0].instanceCount, 10)
          sum_instance += ergebnis
          result = await fetchSparqlData_getinstancecount(sparqlEndpoints[1], element.key);
          ergebnis = parseInt(result[0].instanceCount, 10)
          sum_instance += ergebnis
          result = await fetchSparqlData_getinstancecount(sparqlEndpoints[2], element.key);
          ergebnis = parseInt(result[0].instanceCount, 10)
          sum_instance += ergebnis
          
          element.label = `${element.label} (Instanzen: ${sum_instance})`;
          console.log(sum_instance);
        }
      }
        
        if (subClasses.length === 0) {
          node.isLeaf = true; // Wenn keine Unterklassen oder Instanzen vorhanden sind, setze den Knoten als Blatt
          logLeafData(node); // Logge die Leaf-Daten in der Konsole
        } else {
          node.children = subClasses; // Füge die Unterklassen als Kinder hinzu
        }
        message.success(`Unterklassen/Instanzen für ${node.label} erfolgreich geladen!`);
      } catch (error) {
        message.error(`Fehler beim Laden der Unterklassen/Instanzen für ${node.label}.`);
      }
    }

    // Wird beim Mounten der Komponente ausgeführt
    onMounted(() => {
      createData();
    })

    function handleExpandedKeysChange(expandedKeys: string[]) {
      expandedKeysRef.value = expandedKeys;
    }

    return {
      data: dataRef,
      expandedKeys: expandedKeysRef,
      handleExpandedKeysChange,
      handleLoad
    };
  }
});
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
