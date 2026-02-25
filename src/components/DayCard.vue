<script setup lang="ts">
import { computed } from 'vue';
import IconCloud from '../icons/weather/IconCloud.vue';
import IconRain from '../icons/weather/IconRain.vue';
import IconSun from '../icons/weather/IconSun.vue';

const { isActive } = defineProps<{
  weatherCode: number;
  temperature: number;
  date: Date;
  isActive: boolean;
}>();

const iconColor = computed(() =>
  isActive ? 'var(--color-primary-inverted)' : 'var(--color-primary)',
);
</script>

<template>
  <button class="day-card" :class="{ 'day-card--active': isActive }">
    <div class="day-card__icon">
      <IconSun :color="iconColor" v-if="weatherCode <= 1003" />
      <IconCloud
        :color="iconColor"
        v-if="weatherCode >= 1006 && weatherCode < 1063"
      />
      <IconRain :color="iconColor" v-if="weatherCode >= 1063" />
    </div>
    <h3 class="day-card__date">
      {{ date.toLocaleDateString('ru-RU', { weekday: 'short' }) }}
    </h3>
    <div class="day-card__temperature">
      {{ temperature + '°C' }}
    </div>
  </button>
</template>

<style scoped>
.day-card {
  border: none;
  padding: 14px 22px 20px;
  background: var(--color-bg-card);
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 13px;
  border-radius: 10px;
  box-shadow: 1px 2px 4px 0 var(--color-bg-main);
  color: var(--color-primary);
}

.day-card--active {
  background: var(--color-primary);
  color: var(--color-primary-inverted);
}

.day-card__date {
  font-size: 20px;
  font-weight: 400;
}

.day-card:not(.day-card--active):hover {
  background: var(--color-bg-hover);
  color: var(--color-primary);
}

.day-card__temperature {
  font-weight: 700;
  font-size: 20px;
}
</style>
