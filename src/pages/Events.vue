<template>
  <div>
    <h2>Events ({{ totalEvents }})</h2>
    <p v-if="events.length === 0">No events yet. Add one!</p>

    <!-- Add Event Button -->
    <router-link to="/events/add" class="btn btn-primary mb-3">
      + Add Event
    </router-link>

    <div class="row">
      <div
        class="col-md-4 mb-3"
        v-for="(event, index) in events"
        :key="event.id"
      >
        <!-- Card with hover & click effects -->
        <div
          class="card h-100 event-card"
          @click="viewDetails(index)"
        >
          <EventCard
            :event="event"
            @edit="editEvent(index)"
            @delete="deleteEvent(index)"
            @details="viewDetails(index)"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import EventCard from "../components/EventCard.vue";
import { useRouter } from "vue-router";

const router = useRouter();
const events = ref([]);

onMounted(() => {
  events.value = JSON.parse(localStorage.getItem("events") || "[]");
});

const saveEvents = () => localStorage.setItem("events", JSON.stringify(events.value));

const deleteEvent = (index) => {
  if (confirm("Are you sure you want to delete this event?")) {
    events.value.splice(index, 1);
    saveEvents();
  }
};

const editEvent = (index) => router.push("/events/edit/" + index);
const viewDetails = (index) => router.push("/events/" + index);

const totalEvents = computed(() => events.value.length);
</script>

<style scoped>

.event-card {
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}


.event-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
}


.event-card button {
  cursor: pointer;
}
</style>
