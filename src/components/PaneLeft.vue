<script setup>
import { computed, inject } from 'vue';
import IconLocation from '../icons/IconLocation.vue';
import IconSun from '../icons/weather/IconSun.vue';
import IconCloud from '../icons/weather/IconCloud.vue';
import IconRain from '../icons/weather/IconRain.vue';
import { cityProvide } from '../constants';

const { dayData } = defineProps({
  dayData: Object,
});

const city = inject(cityProvide);

const day = computed(() =>
  new Date(dayData.date).toLocaleDateString('ru-RU', {
    weekday: 'long',
  }),
);

const date = computed(() =>
  new Date(dayData.date).toLocaleDateString('ru-RU', {
    day: 'numeric',
    month: 'long',
    year: 'numeric',
  }),
);

const weatherCode = computed(() => dayData.day.condition.code);
</script>

<template>
  <div class="top">
    <h2 class="left__title">
      {{ day.charAt(0).toUpperCase() + day.slice(1) }}
    </h2>
    <p class="left__date">{{ date }}</p>
    <div class="left__location">
      <IconLocation />
      {{ city }}
    </div>
  </div>
  <div class="bottom">
    <IconSun v-if="weatherCode <= 1003" />
    <IconCloud v-if="weatherCode >= 1006 && weatherCode < 1063" />
    <IconRain v-if="weatherCode >= 1063" />
    <div class="left__temperature">{{ dayData.day.avgtemp_c + '°C' }}</div>
    <div class="left__weather">{{ dayData.day.condition.text }}</div>
  </div>
</template>

<style scoped>
.left__title {
  font-weight: 700;
  font-size: 37px;
  margin-bottom: 16px;
}

.left__date {
  font-weight: 500;
  font-size: 22px;
  margin-bottom: 13px;
}

.left__location {
  font-weight: 600;
  font-size: 20px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.left__temperature {
  font-weight: 700;
  font-size: 50px;
  margin-bottom: 13px;
}

.left__weather {
  font-weight: 700;
  font-size: 30px;
}
</style>
