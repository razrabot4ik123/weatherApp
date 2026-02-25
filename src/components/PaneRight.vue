<script setup>
import { computed } from 'vue';
import Error from './Error.vue';
import Stat from './Stat.vue';
import DayCard from './DayCard.vue';
import CitySelect from './CitySelect.vue';

const props = defineProps({
  error: Object,
  data: Object,
  activeIndex: Number,
});

const emit = defineEmits({
  selectIndex: Number,
});

const errorMap = new Map([[1006, 'Указанный город не найден ']]);

const statData = computed(() => {
  return [
    {
      label: 'Влажность',
      stat: props.data.forecast.forecastday[props.activeIndex].day.avghumidity + '%',
    },
    {
      label: 'Вероятность дождя',
      stat: props.data.forecast.forecastday[props.activeIndex].day.daily_chance_of_rain + '%',
    },
    {
      label: 'Ветер',
      stat: props.data.forecast.forecastday[props.activeIndex].day.maxwind_kph + ' км/ч',
    },
  ];
});

const errorDisplay = computed(() =>
  props.error?.error?.code ? errorMap.get(props.error.error.code) : undefined,
);
</script>

<template>
  <Error :error="errorDisplay" />
  <div v-if="data && data.current && data.forecast">
    <div class="stat__list">
      <Stat
        v-for="(item, index) in statData"
        :key="index"
        class="stat"
        v-bind="item"
      />
    </div>
    <div class="day-card__list">
      <DayCard
        v-for="(item, index) in data.forecast.forecastday"
        :key="item.date"
        :weather-code="item.day.condition.code"
        :temperature="item.day.avgtemp_c"
        :date="new Date(item.date)"
        :is-active="activeIndex === index"
        @click="() => emit('selectIndex', index)"
      />
    </div>
  </div>
  <CitySelect />
</template>

<style scoped>
.stat__list {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 80px;
}

.day-card__list {
  display: flex;
  gap: 1px;
  justify-content: center;
  margin-bottom: 70px;
}
</style>
