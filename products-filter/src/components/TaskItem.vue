<template>
  <div class="task-item">
    <h3 class="task-title">{{ task.title }}</h3>
    <p class="task-text">{{ task.text }}</p>
  </div>
</template>

<script setup lang="ts">
interface Task {
  id: number;
  title: string;
  text: string;
}

defineProps<{
  task: Task;
}>();
</script>

<style scoped>
.task-item {
  background: #ffffff;
  border: 1px solid #e9ecef;
  border-radius: 8px;
  padding: 16px;
  transition: all 0.3s ease;
  cursor: pointer;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.task-item:hover {
  background: #e9ecef;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.task-title {
  margin: 0 0 8px 0;
  color: #2c3e50;
  font-size: 1.2em;
  font-weight: 600;
}

.task-text {
  margin: 0;
  color: #6c757d;
  line-height: 1.4;
}
</style>