<template>
  <div class="app">
    <h1>番茄时钟</h1>
    <PomodoroTimer />
    <TaskManager />
  </div>
</template>

<script setup lang="ts">
import PomodoroTimer from './components/PomodoroTimer.vue'
import TaskManager from './components/TaskManager.vue'
</script>

<style scoped>
.app {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

@media (max-width: 480px) {
  .app {
    padding: 1rem;
  }
  
  h1 {
    font-size: 2rem;
  }
}
</style>