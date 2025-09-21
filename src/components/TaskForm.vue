<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-task'])

const text = ref('')
const category = ref('work')
const priority = ref('medium')

function submit() {
  if (!text.value.trim()) return

  emit('add-task', {
    text: text.value,
    category: category.value,
    priority: priority.value,
  })

  text.value = ''
}
</script>

<template>
  <form class="task-form" @submit.prevent="submit">
    <input v-model="text" placeholder="Task..." />
    <select v-model="category">
      <option value="work">Work</option>
      <option value="personal">Personal</option>
    </select>
    <select v-model="priority">
      <option value="low">Low</option>
      <option value="medium">Medium</option>
      <option value="high">High</option>
    </select>
    <button type="submit" class="add-button">Add Task</button>
  </form>
</template>

<style scoped>
.task-form {
  display: flex;
  gap: 5px;
  margin-bottom: 10px;
}

input,
select {
  border: none;
  background: #f5f5f5;
  font-size: 14px;
  padding: 4px;
  outline: none;
  cursor: pointer;
  border-radius: 6px;
}

.add-button {
  background-color: rgb(2, 119, 8);
  color: #f5f5f5;
  border: none;
  border-radius: 6px;
  padding: 5px;
}
</style>
