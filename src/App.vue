<template>
  <div class="app">
    <div class="header">
      <h1>番茄时钟</h1>
      <a href="https://github.com/hsknemo" target="_blank" class="github-link">
        GitHub
      </a>
    </div>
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

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 0;
}

.github-link {
  padding: 0.5rem 1rem;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.87);
  text-decoration: none;
  font-weight: 500;
  transition: all 0.3s ease;
}

.github-link:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

@media (max-width: 480px) {
  .app {
    padding: 1rem;
  }
  
  .header {
    flex-direction: column;
    gap: 1rem;
    align-items: center;
  }
  
  h1 {
    font-size: 2rem;
  }
  
  .github-link {
    width: 100%;
    text-align: center;
  }
}

@media (prefers-color-scheme: light) {
  .github-link {
    background: #f0f0f0;
    color: #213547;
  }
  
  .github-link:hover {
    background: #e0e0e0;
  }
}
</style>