<template>
  <div>
    <ul>
      <li v-for="book in books" :key="book.id">
        <BookItem :book="book" />
      </li>
    </ul>
  </div>
</template>

<script setup>
import BookItem from './BookItem.vue'

defineProps({
  books: Array
})
</script>