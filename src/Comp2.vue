<script setup lang="ts">
defineProps({
  disabled: {
    type: Boolean,
    default: false,
  },
});
</script>

<template>
  <div class="comp2">
    <h3>Comp2 (конечный компонент)</h3>
    <p>
      Значение disabled: <strong>{{ disabled }}</strong>
    </p>
    <button
      @click="
        () => {
          console.log('click');
        }
      "
      :disabled="disabled"
      class="test-button"
    >
      {{ disabled ? "Заблокирована ❌" : "Разблокирована ✅" }}
    </button>
  </div>
</template>

<style scoped>
.comp2 {
  padding: 20px;
  border: 2px solid #42b983;
  border-radius: 8px;
  background: #f0f9f4;
}

.test-button {
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 4px;
  border: none;
  background: #42b983;
  color: white;
  cursor: pointer;
  margin-top: 10px;
}

.test-button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.test-button:hover:not(:disabled) {
  background: #35a372;
}
</style>
