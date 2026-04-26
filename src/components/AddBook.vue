<template>
  <div style="margin: 10px 0;">
    <input v-model="title" placeholder="Название книги" />
    <select v-model="category">
      <option value="" disabled>Выберите категорию</option>
      <option value="Программирование">Программирование</option>
      <option value="Художественная литература">Художественная литература</option>
      <option value="Наука">Наука</option>
      <option value="История">История</option>
    </select>
    <button @click="addBook">Добавить книгу</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-book'])

const title = ref('')
const category = ref('')

const addBook = () => {
  if (!title.value.trim() || !category.value) {
    alert('Заполните название и выберите категорию!')
    return
  }

  emit('add-book', {
    title: title.value,
    category: category.value
  })

  // Очищаем форму
  title.value = ''
  category.value = ''
}
</script>