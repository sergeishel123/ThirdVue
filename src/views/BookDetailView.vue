<template>
  <div>
    <h1>Детали книги</h1>
    <p v-if="book">
      <strong>Название:</strong> {{ book.title }}<br>
      <strong>Категория:</strong> {{ book.category }}
    </p>
    <p v-else>Книга не найдена.</p>
    <router-link to="/books">← Назад к списку</router-link>
  </div>
</template>

<script setup>
import { useRoute } from 'vue-router'
import { ref, onMounted } from 'vue'

const route = useRoute()
const book = ref(null)

// имитируем базу данных прямо в компоненте, как я понял
const mockDatabase = [
  { id: 1, title: 'Vue.js для начинающих', category: 'Программирование' },
  { id: 2, title: 'JavaScript: Полное руководство', category: 'Программирование' },
  { id: 3, title: 'Романтика в книгах', category: 'Художественная литература' }
]

onMounted(() => {
  const id = parseInt(route.params.id)
  book.value = mockDatabase.find(b => b.id === id) || null
})
</script>