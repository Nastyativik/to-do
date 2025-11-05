
<template>
  <div class="task">
    <h1>Список дел</h1>
    <TaskItem
      v-for="task in tasks"
      :task="task"
    />
  </div>
</template>

<script setup lang="ts">
import TaskItem from './TaskItem.vue'

const tasks = [
  {
    id: 1,
    title: "Купить продукты",
    text: "Молоко, хлеб, яйца, бананы"
  },
  {
    id: 2,
    title: "Погулять с собакой",
    text: "Прогулка в парке не менее 30 минут"
  },
  {
    id: 2,
    title: "Поспать",
    text: "Сон ночью должен составлять не менее 8 часов"
  },
]

</script>
<style>
.task {
  display: flex;
  flex-direction: column;
  gap: 20px;
  width: 100%;
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}
</style> 
