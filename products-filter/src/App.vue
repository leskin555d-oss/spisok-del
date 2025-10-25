<template>
  <div class="app-container">
    <div class="tasks-section">
      <h1>Мой список дел</h1>
      <div class="tasks-container">
        <TaskItem 
          v-for="task in tasks" 
          :key="task.id" 
          :task="task" 
        />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import TaskItem from "./components/TaskItem.vue";

interface Task {
  id: number;
  title: string;
  text: string;
}

const tasks = ref<Task[]>([
  {
    id: 1,
    title: "Завершить проект",
    text: "Доделать финальные правки в коде и протестировать функционал"
  },
  {
    id: 2,
    title: "Купить продукты",
    text: "Молоко, хлеб, яйца, фрукты и овощи для ужина"
  },
  {
    id: 3,
    title: "Записаться к врачу",
    text: "Позвонить в поликлинику и записаться на прием к терапевту"
  },
  {
    id: 4,
    title: "Прочитать книгу",
    text: "Закончить чтение книги по Vue.js до конца недели"
  },
  {
    id: 5,
    title: "Сделать уборку",
    text: "Помыть полы, протереть пыль и разобрать вещи в шкафу"
  }
]);
</script>

<style>
.app-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.tasks-section {
  padding: 20px;
}

.tasks-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

h1 {
  color: #ccd9e6;
  margin-bottom: 20px;
  text-align: center;
}
</style>