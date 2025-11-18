<template>
  <div class="mt-5">
    <h1 class="text-center">Welcome to SK-Abucayan Hub</h1>
    <p class="lead text-center mb-4">Manage SK events and registrations easily. Stay updated with all our upcoming youth activities.</p>

    <!-- Dashboard cards -->
    <div class="row justify-content-center mb-4">
      <div class="col-md-3 mb-3">
        <div class="card text-center bg-primary text-white">
          <div class="card-body">
            <h5 class="card-title">Total Events</h5>
            <p class="card-text display-6">{{ totalEvents }}</p>
          </div>
        </div>
      </div>
      <div class="col-md-3 mb-3">
        <div class="card text-center bg-success text-white">
          <div class="card-body">
            <h5 class="card-title">Total Registrations</h5>
            <p class="card-text display-6">{{ totalRegistrations }}</p>
          </div>
        </div>
      </div>
    </div>

    <div class="text-center">
      <router-link to="/events" class="btn btn-primary btn-lg">View Events</router-link>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';

const events = ref([]);
const registrations = ref([]);

onMounted(() => {
  events.value = JSON.parse(localStorage.getItem('events') || '[]');
  registrations.value = JSON.parse(localStorage.getItem('registrations') || '[]');
});

const totalEvents = computed(() => events.value.length);
const totalRegistrations = computed(() => registrations.value.length);
</script> 