<template>
  <nav class="navbar navbar-expand-lg px-3 custom-navbar">
    <a class="navbar-brand brand-white" href="#">SKHub</a>

    <div class="ms-auto">
      <router-link class="btn btn-outline-light me-2" to="/">Home</router-link>
      <router-link class="btn btn-outline-light me-2" to="/events">Events</router-link>
      <router-link class="btn btn-outline-light me-2" to="/news">Announcement</router-link>
      <router-link class="btn btn-primary" to="/register">Register</router-link>
    </div>
  </nav>
</template>

<style scoped>
.custom-navbar {
  background-color: #198754; /* same as Bootstrap bg-success */
}

.brand-white {
  color: white !important;   /* ONLY SKConnect turns white */
}
</style>
