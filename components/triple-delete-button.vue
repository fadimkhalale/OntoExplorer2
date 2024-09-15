<script setup lang="ts">
import { defineProps, defineEmits } from 'vue';

const props = defineProps({
  triple: {
    type: Array,
    required: true,
  },
});

const emits = defineEmits(['deleted']);

async function checkAndCreateDS(subjekt, predikat, objekt) {
  const url = 'http://localhost:9030/$/datasets';
  const datasetName = 'DeletedData';
  const username = 'admin';
  const password = 'iph6AsaePaer';

  const headers = new Headers();
  headers.append('Content-Type', 'application/x-www-form-urlencoded');
  headers.append('Authorization', `Basic ${btoa(`${username}:${password}`)}`);

  // Funktion zur Überprüfung, ob das Dataset bereits existiert
  async function datasetExists() {
    const response = await fetch(url, {
      method: 'GET',
      headers,
    });

    if (response.ok) {
      const datasets = await response.json();
      return datasets.datasets.some(dataset => dataset['ds.name'] === `/${datasetName}`);
    } else {
      throw new Error(`Fehler beim Abrufen der Datasets: ${response.statusText}`);
    }
  }

  // Funktion zum Erstellen des Datasets
  async function createDataset() {
    const body = new URLSearchParams();
    body.append('dbName', datasetName);
    body.append('dbType', 'tdb');

    const response = await fetch(url, {
      method: 'POST',
      headers,
      body: body.toString(),
    });

    if (response.ok) {
      console.log(`Das Dataset "${datasetName}" wurde erfolgreich erstellt.`);
    } else {
      console.error(`Fehler beim Erstellen des Datasets: ${response.statusText}`);
    }
  }

  // Funktion zum Einfügen des RDF-Triples
  async function insertData(subjekt, predikat, objekt) {
    const updateUrl = `http://localhost:9030/${datasetName}/update`;

    const updateHeaders = new Headers();
    updateHeaders.append('Content-Type', 'application/x-www-form-urlencoded');
    updateHeaders.append('Authorization', `Basic ${btoa(`${username}:${password}`)}`); // Authorization-Header hinzufügen

    const body = new URLSearchParams();
    body.append('update', `PREFIX ex: <http://example.org/> INSERT DATA { <${subjekt}> <${predikat}> "${objekt}" . }`);

    const response = await fetch(updateUrl, {
      method: 'POST',
      headers: updateHeaders,
      body: body.toString(),
    });

    if (response.ok) {
      console.log('Das RDF-Triple wurde erfolgreich eingefügt.');
    } else {
      console.error(`Fehler beim Einfügen des RDF-Triples: ${response.statusText}`);
    }
  }

  try {
    const exists = await datasetExists();
    if (!exists) {
      await createDataset();
    }
    await insertData(subjekt, predikat, objekt);
  } catch (error) {
    console.error('Fehler:', error);
  }
}

async function del_triple() {
  await checkAndCreateDS(props.triple[0], props.triple[1], props.triple[2]);
  console.log(`Tripel gelöscht: ${props.triple[0]}, ${props.triple[1]}, ${props.triple[2]}`);
  emits('deleted');
}
</script>

<template>
  <NButton size="tiny" color="red" @click="del_triple()">
    Delete
  </NButton>
</template>

