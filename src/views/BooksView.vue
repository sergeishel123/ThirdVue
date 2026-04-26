<template>
  <div>
    <!-- Фильтр по категориям -->
    <select v-model="selectedCategory" @change="filterBooks">
      <option value="Все категории">Все категории</option>
      <option v-for="cat in uniqueCategories" :key="cat" :value="cat">{{ cat }}</option>
    </select>

    <!-- Форма добавления книги -->
    <AddBook @add-book="handleAddBook" />


    <h2>Список книг</h2>

    <!-- Список книг -->
    <ul>
      <li v-for="book in filteredBooks" :key="book.id">
        <BookItem :book="book" />
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import AddBook from '../components/AddBook.vue'
import BookItem from '../components/BookItem.vue'
import booksData from '../assets/books.json'


const allBooks = ref([...booksData])

// Категории
const uniqueCategories = ref([...new Set(allBooks.value.map(b => b.category))])


// Текущая выбранная категория
const selectedCategory = ref('Все категории')

// Отфильтрованные 
const filteredBooks = ref([...allBooks.value])

// Фильтрация при изменении select
const filterBooks = () => {
  if (selectedCategory.value === 'Все категории') {
    filteredBooks.value = [...allBooks.value]
  } else {
    filteredBooks.value = allBooks.value.filter(book => book.category === selectedCategory.value)
  }
}




// Добавление новой книги
const handleAddBook = (newBook) => {
  newBook.id = Date.now() // простой ID
  allBooks.value.push(newBook)
  
  // Обновляем список категорий, если новая
  if (!uniqueCategories.value.includes(newBook.category)) {
    uniqueCategories.value.push(newBook.category)
  }
  

  // Применяем текущий фильтр
  filterBooks()
}



// При загрузке-  показываем все книги
onMounted(() => {
  filteredBooks.value = [...allBooks.value]
})
</script>