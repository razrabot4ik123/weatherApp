<script setup lang="ts">
const { label = 'Не задано', stat = 'Не задано' } = defineProps<{
  label: string;
  stat: string;
}>();
</script>

<template>
  <div class="stat">
    <div class="stat__name">{{ label }}</div>
    <div class="stat__value">{{ stat }}</div>
  </div>
</template>

<style scoped>
.stat {
  display: flex;
  justify-content: space-between;
  gap: 15px;
}

.stat__name {
  font-weight: 700;
  font-size: 28px;
}

.stat__value {
  font-weight: 500;
  font-size: 28px;
}
</style>
