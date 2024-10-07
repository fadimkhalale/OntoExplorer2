<template>
  <CardBaseWidget>
    <NButton @click="$emit('back')">Zurück</NButton>
    <PredicateObjectList :label="$props.label"/>
  </CardBaseWidget>
</template>
<script setup lang="ts">
import PredicateObjectList from "~/components/widget/ressources-component/PredicateObjectList.vue";

defineProps(['label'])
defineEmits(['back'])
</script>