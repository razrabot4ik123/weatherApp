<script setup></script>

<template>
  <button class="button">
    <slot />
  </button>
</template>

<style scoped>
.button {
  border: none;
  border-radius: 10px;
  background: var(--color-gradient);
  padding: 14px;
  font-family: var(--font-montserrat);
  font-size: 20px;
  font-weight: 600;
  color: var(--color-primary);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  width: 100%;
}

.button:hover {
  background: var(--color-gradient-inverted);
}
</style>
