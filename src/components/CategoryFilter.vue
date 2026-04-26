<template>
  <div style="margin-bottom: 20px;">
    <label>Фильтр по категории: </label>
    <select v-model="selectedCategory" @change="emitFilter">
      <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
    </select>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  categories: Array
})

const emit = defineEmits(['filter-changed'])

const selectedCategory = ref(props.categories[0])

const emitFilter = () => {
  emit('filter-changed', selectedCategory.value)
}
</script>