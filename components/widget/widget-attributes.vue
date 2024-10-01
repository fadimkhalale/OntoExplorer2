<template>
  <card-base-widget title="Attribute">
    <n-scrollbar>
      <n-space>
        <n-button v-for="button in props.options"
                  secondary
                  @click="toggleButton(button)"
                  :type="modelValue.includes(button) ? 'primary': 'default'"
                  :key="button">
          {{ button }}
        </n-button>
      </n-space>
    </n-scrollbar>
  </card-base-widget>
</template>

<script setup lang="ts">
const modelValue = defineModel("modelValue")

const props = defineProps({
  options: {
    type: Array as PropType<Array<string>>,
    default: ()=>([])
  },
  loading: {
    type: Boolean,
    default: false
  }
})

// SPARQL-Endpunkt für Abfragen
// const sparqlEndpoint = ref('https://meta-pfarrerbuch.evangelische-archive.de/meta-daten/vocabulary/');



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



// Umschalten der Buttons
function toggleButton(name: string) {
  if(modelValue.value.includes(name)){
    modelValue.value = modelValue.value.filter((n: string) => n !== name)
  } else {
    modelValue.value = [...modelValue.value, name]
  }
}
</script>
