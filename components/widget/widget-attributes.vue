<template>
  <div>
    <h3>Attribute</h3>
    <ul>
      <li v-for="attributeItem in attributes" :key="attributeItem.attribute.value">
        {{ attributeItem.label ? attributeItem.label.value : attributeItem.attribute.value }}
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface AttributeItem {
  attribute: { value: string };
  label?: { value: string };
}

const attributes = ref<AttributeItem[]>([])

const fetchAttributes = async () => {
  const endpoint = 'DEIN_SPARQL_ENDPOINT_URL'
  const query = `
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    SELECT ?attribute ?label WHERE {
      ?attribute a rdf:Property .
      OPTIONAL { ?attribute rdfs:label ?label }
    }
  `

  const response = await $fetch(endpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ query })
  }) as { results: { bindings: any[] } };

  attributes.value = response.results.bindings.map(item => ({
    attribute: { value: item.attribute.value },
    label: item.label ? { value: item.label.value } : undefined,
  }))
}

onMounted(fetchAttributes)
</script>
