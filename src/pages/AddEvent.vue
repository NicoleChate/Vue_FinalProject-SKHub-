<template>
  <div class="container mt-5 add-event-container">
    <h2 class="text-center mb-4">Add New Event</h2>

    <div class="card shadow-sm p-4">
      <form @submit.prevent="submitForm">
        
        <div class="mb-3">
          <label class="form-label fw-bold">Event Title</label>
          <input
            v-model="form.title"
            type="text"
            placeholder="Enter event title"
            class="form-control form-control-lg input-hover"
            required
          />
        </div>

        
        <div class="mb-3">
          <label class="form-label fw-bold">Description</label>
          <textarea
            v-model="form.description"
            placeholder="Enter event description"
            class="form-control form-control-lg input-hover"
            rows="4"
            required
          ></textarea>
        </div>

       
        <div class="mb-3">
          <label class="form-label fw-bold">Date</label>
          <input
            v-model="form.date"
            type="text"
            placeholder="YYYY-MM-DD"
            class="form-control form-control-lg input-hover"
            required
          />
        </div>

        
        <div class="mb-3">
          <label class="form-label fw-bold">Time</label>
          <input
            v-model="form.time"
            type="text"
            placeholder="HH:MM"
            class="form-control form-control-lg input-hover"
            required
          />
        </div>

       
        <div class="mb-3">
          <label class="form-label fw-bold">Event Image</label>
          <input type="file" @change="handleFile" class="form-control form-control-lg input-hover" />
          <div v-if="form.image" class="mt-3 text-center">
            <img :src="form.image" alt="Preview" class="img-thumbnail preview-image">
          </div>
        </div>

       
        <div class="d-grid mt-3">
          <button class="btn btn-primary btn-lg hover-button">
            + Add Event
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive, watch, onMounted } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();

// Load saved form from localStorage if exists
const savedForm = JSON.parse(localStorage.getItem("eventForm") || "{}");
const form = reactive({
  title: savedForm.title || "",
  description: savedForm.description || "",
  date: savedForm.date || "",
  time: savedForm.time || "",
  image: savedForm.image || ""
});

// Watch form changes and save to localStorage
watch(
  form,
  (newForm) => {
    localStorage.setItem("eventForm", JSON.stringify(newForm));
  },
  { deep: true }
);

const handleFile = (event) => {
  const file = event.target.files[0];
  if (!file) return;

  const reader = new FileReader();
  reader.onload = () => form.image = reader.result;
  reader.readAsDataURL(file);
};

const submitForm = () => {
  const events = JSON.parse(localStorage.getItem("events") || "[]");
  events.push({ id: Date.now().toString(), ...form });
  localStorage.setItem("events", JSON.stringify(events));


  Object.keys(form).forEach(key => form[key] = "");
  localStorage.removeItem("eventForm");

  router.push("/events");
};
</script>
