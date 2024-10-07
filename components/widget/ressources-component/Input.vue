<template>
  <div>
    <input v-model="sparqlLabel" placeholder="Label hier eingeben..." style="width: 300px"/>
    <button @click="returnLabel" style="margin-left: 1em">Lade Prädikate & Objekte</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      sparqlLabel: ''
    };
  },
  methods: {
    returnLabel() {
      // Emit an event with the input value
      this.$emit('label-passed', this.sparqlLabel);
    }
  }
}
</script>

<style scoped>

</style>
