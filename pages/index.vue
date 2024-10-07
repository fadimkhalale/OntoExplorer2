<script setup lang="ts">
const attributesSelected = ref([])
const attributesOptions = ref(['label', 'type', 'comment', 'domain', 'range', 'subPropertyOf', 'property',])

const detailLabel = ref(undefined)
</script>

<template>
  <div class="lg:grid grid-cols-[400px_1fr] grid-rows-12  gap-4 flex flex-col h-full">
    <section class="row-span-4 col-start-1 lg:min-h-0 min-h-64">
      <WidgetKnowlegeBase/>
    </section>
    <section class="row-span-5 col-start-1 lg:min-h-0 min-h-64">
      <WidgetClassHierarchy/>
    </section>
    <section class="row-span-3 col-start-1 lg:min-h-0 min-h-32">
      <WidgetAttributes v-model="attributesSelected" :options="attributesOptions"/>
    </section>
    <section class="col-start-2 row-start-1 row-span-full lg:min-h-0 min-h-128">
      <WidgetRessources @click-row="(row)=>detailLabel = row?.label?.value" v-if="!detailLabel"/>
      <WidgetDetail :label="detailLabel" v-else @back="detailLabel = undefined"/>
    </section>
    <section class="row-span-full col-start-3 lg:min-h-0 min-h-64">
      <WidgetFilter/>
    </section>
  </div>

</template>
