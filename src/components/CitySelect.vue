<script setup lang="ts">
import { inject, ref, type Ref } from 'vue';
import Button from './Button.vue';
import Input from './Input.vue';
import IconLocation from '../icons/IconLocation.vue';
import { cityProvide } from '../constants';

const city = inject<Ref<string>>(cityProvide)!;
const inputValue = ref(city.value);

const isEdited = ref(false);

function select() {
  isEdited.value = false;
  city.value = inputValue.value;
}

function edit() {
  isEdited.value = true;
}
</script>

<template>
  <div v-if="isEdited" class="city__input">
    <Input
      v-model="inputValue"
      v-focus
      placeholder="Введите город"
      @keyup.enter="select"
    />
    <Button @click="select">Сохранить</Button>
  </div>
  <Button v-else @click="edit">
    <IconLocation />
    Изменить город
  </Button>
</template>

<style scoped>
.city__input {
  display: flex;
  gap: 12px;
}
</style>
