<script setup lang="ts">
import Navbar from './components/layout/Navbar.vue'
</script>

<template>
  <div>
    <Navbar />
  </div>
  <main class="min-h-screen bg-gray-50">
    <RouterView />
  </main>
</template>

<style scoped></style>
