<template>
  <div style="padding: 20px;">
    <!-- Кнопка назад -->
    <button @click="$router.push('/books')" style="margin-bottom: 20px;">
      ← Назад к списку
    </button>

    <div v-if="book">
      <h1>{{ book.title }}</h1>
      <p><strong>Автор:</strong> {{ book.author || 'Не указан' }}</p>
      <p><strong>Категория:</strong> {{ book.category }}</p>
      <p><strong>Описание:</strong></p>
      <p>{{ book.description || 'Описание отсутствует.' }}</p>
      

    </div>

    <div v-else>
      <h2>Книга не найдена 😢</h2>
      <p>Возможно, она была удалена или ссылка неверна.</p>
      <router-link to="/books">Вернуться к списку</router-link>
    </div>
  </div>
</template>

<script setup>
import { useRoute } from 'vue-router'
import { ref, onMounted } from 'vue'
import booksData from '@/assets/books.json'

const route = useRoute()
const book = ref(null)



// Функция для загрузки всех книг 
const getAllBooks = () => {
  const saved = localStorage.getItem('addedBooks')
  const addedBooks = saved ? JSON.parse(saved) : []
  return [...booksData, ...addedBooks]
}

onMounted(() => {

  const id = parseInt(route.params.id)
  
  // Ищем книгу в общем списке
  const allBooks = getAllBooks()
  book.value = allBooks.find(b => b.id === id) || null
})
</script>