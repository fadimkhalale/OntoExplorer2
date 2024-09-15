<template>
  <div id="app">
    <Input @label-passed="handleLabelPassed"/>
    <PredicateObjectList v-if="labelFromInput" :label="labelFromInput" />
  </div>
</template>

<script>
import PredicateObjectList from './ressources-component/PredicateObjectList.vue';
import Input from "./ressources-component/Input.vue";

export default {
  components: {
    Input,
    PredicateObjectList
  },
  data() {
    return {
      labelFromInput: ''
    };
  },
  methods: {
    handleLabelPassed(label) {
      this.labelFromInput = label;
    }
  }
};
</script>

<style scoped>

#app {
  font-family: Tahoma;
}

</style>


