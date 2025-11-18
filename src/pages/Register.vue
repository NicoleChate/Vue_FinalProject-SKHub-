<template>
  <div class="container mt-5 registration-container">
    <h2 class="text-center mb-4">Register for an Event</h2>

    <div class="card shadow-sm p-4 mb-4">
      <form @submit.prevent="submitForm">
      
        <div class="mb-3">
          <label class="form-label fw-bold">Full Name</label>
          <input 
            v-model="form.name" 
            type="text" 
            placeholder="Enter your full name" 
            class="form-control form-control-lg input-hover" 
            required
          />
        </div>

        
        
        <div class="mb-3">
          <label class="form-label fw-bold">Email Address</label>
          <input 
            v-model="form.email" 
            type="email" 
            placeholder="Enter your email" 
            class="form-control form-control-lg input-hover" 
            required
          />
        </div>

        
        <div class="mb-3">
          <label class="form-label fw-bold">Select Event</label>
          <select v-model="form.eventId" class="form-select form-select-lg input-hover" required>
            <option disabled value="">Choose an Event</option>
            <option v-for="event in events" :key="event.id" :value="event.id">
              {{ event.title }}
            </option>
          </select>
        </div>

       
        <div class="d-grid">
          <button class="btn btn-primary btn-lg hover-button">Register Now</button>
        </div>
      </form>
    </div>

    
    <p v-if="successMessage" class="text-success text-center fw-bold mb-4">
      {{ successMessage }}
    </p>

   
    <div v-if="registrations.length" class="card shadow-sm p-3">
      <h4 class="mb-3">Registered Participants:</h4>
      <ul class="list-group list-group-flush">
        <li class="list-group-item" v-for="reg in registrations" :key="reg.id">
          <strong>{{ reg.name }}</strong> — {{ getEventTitle(reg.eventId) }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, onMounted, watch } from "vue";

const form = reactive({ name: "", email: "", eventId: "" });
const successMessage = ref("");
const events = ref([]);
const registrations = ref([]);

// Load data from localStorage
onMounted(() => {
  events.value = JSON.parse(localStorage.getItem("events") || "[]");
  registrations.value = JSON.parse(localStorage.getItem("registrations") || "[]");

  // Load saved form data if exists
  const savedForm = JSON.parse(localStorage.getItem("registrationForm") || "{}");
  form.name = savedForm.name || "";
  form.email = savedForm.email || "";
  form.eventId = savedForm.eventId || "";
});

// Save form data to localStorage 
watch(form, (newForm) => {
  localStorage.setItem("registrationForm", JSON.stringify(newForm));
}, { deep: true });

// Submit registration
const submitForm = () => {
  const newReg = { id: Date.now().toString(), ...form };
  registrations.value.push(newReg);
  localStorage.setItem("registrations", JSON.stringify(registrations.value));

  successMessage.value = `Thank you ${form.name}, you are registered!`;

  // Clear form and saved data
  form.name = "";
  form.email = "";
  form.eventId = "";
  localStorage.removeItem("registrationForm");
};

// Get event title
const getEventTitle = (id) => {
  const event = events.value.find(e => e.id === id);
  return event ? event.title : "Unknown Event";
};

// Watch for deleted events
watch(events, (newEvents) => {
  const validEventIds = newEvents.map(e => e.id);
  registrations.value = registrations.value.filter(reg => validEventIds.includes(reg.eventId));
  localStorage.setItem("registrations", JSON.stringify(registrations.value));
}, { deep: true });
</script>

<style scoped>
.registration-container {
  max-width: 600px;
}


.input-hover {
  transition: 0.3s;
}
.input-hover:focus {
  box-shadow: 0 0 10px rgba(13, 110, 253, 0.3);
  border-color: #0d6efd;
}


.hover-button {
  transition: 0.2s;
}
.hover-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(13, 110, 253, 0.3);
}

.card {
  border-radius: 12px;
}


.list-group-item {
  font-size: 1rem;
  transition: 0.2s;
}
.list-group-item:hover {
  background-color: #f8f9fa;
}
</style>
