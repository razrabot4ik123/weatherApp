<script setup>
import { onMounted, provide, ref, watch } from 'vue';
import PaneRight from './components/PaneRight.vue';
import { cityProvide } from './constants';
import PaneLeft from './components/PaneLeft.vue';

const API_ENDPOINT = 'http://api.weatherapi.com/v1';

const data = ref();
const error = ref();
const activeIndex = ref(0);
const city = ref('Москва');

provide(cityProvide, city);

watch(city, () => getCity(city.value));

onMounted(() => {
  getCity(city.value);
});

async function getCity(city) {
  const params = new URLSearchParams({
    q: city,
    lang: 'ru',
    key: '804a6316178f424f896154853262402',
    days: 3,
  });
  const response = await fetch(
    `${API_ENDPOINT}/forecast.json?${params.toString()}`,
  );
  if (!response.ok) {
    error.value = await response.json();
    data.value = null;
    return;
  }
  error.value = null;
  data.value = await response.json();
}
</script>

<template>
  <main class="main">
    <div class="left">
      <PaneLeft v-if="data" :day-data="data.forecast.forecastday[activeIndex]" />
    </div>
    <div class="right">
      <PaneRight
        :data
        :error
        :active-index="activeIndex"
        @select-index="(index) => (activeIndex = index)"
      />
    </div>
  </main>
</template>

<style scoped>
.main {
  display: flex;
}

.left {
  width: 500px;
  border-radius: 30px;
  background-image: url('/left-bg.jpg');
  background-size: cover;
  background-repeat: no-repeat;
  padding: 48px 32px 84px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transform: translateX(60px);
  z-index: 2;
}

.right {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
  background: var(--color-bg-main);
  padding: 60px 50px 60px 120px;
  border-radius: 25px;
  min-height: 623px;
}
</style>
