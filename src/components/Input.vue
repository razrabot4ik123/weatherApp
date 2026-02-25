<script setup lang="ts">
const data = defineModel({ required: true });
</script>

<template>
  <input v-model="data" class="input" />
</template>

<style scoped>
.input {
  color: var(--color-primary);
  border-radius: 10px;
  background: var(--color-bg-card);
  box-shadow: 1px 2px 4px 0px var(--color-bg-main);
  border: none;
  padding: 14px 18px;
  font-size: 18px;
}

.input::placeholder {
  color: var(--color-text-placeholder);
}
</style>
