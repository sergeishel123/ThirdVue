<template>
  <div style="margin-bottom: 15px; border-bottom: 1px solid #eee; padding-bottom: 10px;">
    <strong style="font-size: 1.1em;">{{ book.title }}</strong><br>
    <span style="color: #666;">Категория: {{ book.category }}</span><br>
    

    <router-link :to="'/book/' + book.id" style="color: teal; text-decoration: none;">
      Подробнее &rarr;
    </router-link>
  </div>
</template>

<script setup>
defineProps({
  book: Object
})
</script>