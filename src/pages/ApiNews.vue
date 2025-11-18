<template>
  <div>
    <h2>Latest Youth Announcements</h2>
    <p v-if="news.length === 0">Loading...</p>
    <ul class="list-group mt-3">
      <li v-for="item in news" :key="item.id" class="list-group-item">
        {{ item.title }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const news = ref([]);

onMounted(async () => {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=5"); 
    news.value = await res.json();
  } catch (err) {
    console.error(err);
  }
});
</script>
