<template>
  <div>
    <h2>{{ event.title }}</h2>
    <p>{{ event.description }}</p>
    <p v-if="event.image"><img :src="event.image" class="img-thumbnail mb-2" style="max-width:300px;"></p>
    <p class="text-muted">Date: {{ event.date }} | Time: {{ event.time }}</p>
    <router-link to="/events" class="btn btn-success">Back to Events</router-link>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const events = JSON.parse(localStorage.getItem("events") || "[]");
const index = Number(route.params.id);
const event = ref(events[index]);
</script>
