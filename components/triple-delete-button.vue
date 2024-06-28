<script setup lang="ts">
import { useMessage } from 'naive-ui'

// Ich glaube, das importieren von Variablen ging so:

// import {subj, pred, obj} from 'listenelement'

// Dabei sollten im listenelement darüber die values 
// des Listenelementes gebindet werden
// Wie das in Vue geht, steht hier
// https://vuejs.org/guide/essentials/template-syntax.html


const message = useMessage();

// diese Funktion müsste die ein Tripel von der 
// parent-Listenkomponente übergeben bekommen.
// diese Funktion würde auch das Schreiben auf die 
// lokale Fuseki übernehmen.
function del_triple() {
    delete(message.info('Delete'));
}

</script>

<template>
    <NButton v-on:click="del_triple()" size='tiny' color='red' >Delete</NButton>
</template>
