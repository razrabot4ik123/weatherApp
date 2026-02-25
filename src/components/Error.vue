<script setup lang="ts">
defineProps<{
  error?: string;
}>();
</script>

<template>
  <div class="error" v-if="error">
    {{ error }}
  </div>
</template>

<style scoped>
.error {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  font-size: 18px;
  padding: 15px;
  text-align: center;
  background: var(--color-bg-card);
  border-radius: 0 0 25px 25px;
}
</style>
