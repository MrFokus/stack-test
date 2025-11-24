<script setup lang="ts">
import Comp2 from './Comp2.vue';
</script>

<template>
  <div class="comp1">
    <h2>Comp1 (промежуточный компонент)</h2>
    <p>Явно передаем <code>:disabled="false"</code> в Comp2</p>
    <Comp2 :disabled="false" />
  </div>
</template>

<style scoped>
.comp1 {
  padding: 20px;
  border: 2px solid #3498db;
  border-radius: 8px;
  background: #ebf5fb;
  margin: 20px 0;
}

code {
  background: #fff;
  padding: 2px 6px;
  border-radius: 3px;
  font-family: monospace;
  color: #e74c3c;
}
</style>
