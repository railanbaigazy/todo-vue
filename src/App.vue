<script setup>
import { ref } from 'vue'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'
import { computed } from 'vue'

const tasks = ref([])
const selectedCategory = ref('all')
const selectedPriority = ref('all')

const incompleteCount = computed(() => tasks.value.filter((task) => !task.completed).length)
const filteredTasks = computed(() =>
  tasks.value.filter(
    (task) =>
      (selectedCategory.value === 'all' || task.category === selectedCategory.value) &&
      (selectedPriority.value === 'all' || task.priority === selectedPriority.value),
  ),
)

function addTask(task) {
  tasks.value.push({
    id: Date.now(),
    text: task.text,
    category: task.category,
    priority: task.priority,
    completed: false,
  })
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function toggleTask(id) {
  const task = tasks.value.find((task) => task.id === id)

  if (task) task.completed = !task.completed
}
</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="50" height="50" />

    <h1>To-Do</h1>
  </header>

  <main>
    <TaskForm @add-task="addTask" />

    <div class="filters">
      <label class="filter-group">
        <span class="label">Category:</span>
        <select v-model="selectedCategory" class="select">
          <option value="all">All</option>
          <option value="work">Work</option>
          <option value="personal">Personal</option>
        </select>
      </label>

      <label class="filter-group">
        <span class="label">Priority:</span>
        <select v-model="selectedPriority" class="select">
          <option value="all">All</option>
          <option value="low">Low</option>
          <option value="medium">Medium</option>
          <option value="high">High</option>
        </select>
      </label>
    </div>

    <p class="counter">Incomplete tasks: {{ incompleteCount }}</p>

    <TaskList :tasks="filteredTasks" @delete-task="deleteTask" @toggle-task="toggleTask" />
  </main>
</template>

<style scoped>
header {
  text-align: center;
  margin-bottom: 1.5rem;
}

.logo {
  display: block;
  margin: 0 auto 1rem;
}

.filters {
  display: flex;
  gap: 15px;
  margin: 20px 0;
  justify-content: center;
  flex-wrap: wrap;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 6px;
  background: #f5f5f5;
  padding: 6px 12px;
  border-radius: 20px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.label {
  font-weight: 500;
  color: #333;
}

.select {
  border: none;
  background: transparent;
  font-size: 14px;
  padding: 4px;
  outline: none;
  cursor: pointer;
}

.select option {
  padding: 6px;
}

.counter {
  font-weight: bold;
  text-align: center;
  margin-bottom: 15px;
}
</style>
