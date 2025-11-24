<script setup>
import Comp1 from "./Comp1.vue";
</script>

<template>
  <div id="app">
    <h1>Vue 3 - Проблема приоритета атрибутов</h1>

    <Comp1 disabled />
  </div>
</template>

<style scoped>
#app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  color: #2c3e50;
}

h1 {
  color: #2c3e50;
  border-bottom: 3px solid #42b983;
  padding-bottom: 10px;
}

.problem-description {
  background: #fff3cd;
  border: 2px solid #ffc107;
  border-radius: 8px;
  padding: 20px;
  margin: 20px 0;
}

.expected-result {
  background: #d1ecf1;
  border: 2px solid #0c5460;
  border-radius: 8px;
  padding: 20px;
  margin: 20px 0;
}

code {
  background: #f4f4f4;
  padding: 2px 6px;
  border-radius: 3px;
  font-family: monospace;
  color: #e74c3c;
}
</style>
