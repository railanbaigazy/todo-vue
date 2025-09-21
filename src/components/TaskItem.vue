<script setup>
defineProps({
  task: { type: Object, required: true },
})

const emit = defineEmits(['delete-task', 'toggle-task'])
</script>

<template>
  <div class="task-item">
    <div class="task-content" @click="emit('toggle-task')">
      <span class="status" :class="{ done: task.completed }"> ✔ </span>
      <span class="text" :class="{ completed: task.completed }">
        {{ task.text }}
      </span>
      <span class="badge category">{{ task.category }}</span>
      <span class="badge priority" :class="task.priority">
        {{ task.priority }}
      </span>
    </div>
    <button class="delete" @click.stop="emit('delete-task')">✖</button>
  </div>
</template>

<style scoped>
.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  margin-bottom: 6px;
  background: #f9f9f9;
  border-radius: 6px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: 0.2s ease;
}
.task-item:hover {
  background: #f1f1f1;
}

.task-content {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-grow: 1;
  padding-right: 8px;
}

.status {
  font-size: 14px;
  color: lightgray;
  transition: color 0.2s ease;
}
.status.done {
  color: green;
}

.text {
  flex-grow: 1;
  font-weight: 500;
  color: black;
}
.text.completed {
  text-decoration: line-through;
  color: gray;
}

.badge {
  font-size: 12px;
  padding: 2px 6px;
  border-radius: 4px;
  color: white;
  text-transform: capitalize;
}
.badge.category {
  background: #0077b6;
}
.badge.priority.low {
  background: #6a994e;
}
.badge.priority.medium {
  background: #f8961e;
}
.badge.priority.high {
  background: #d62828;
}

.delete {
  border: none;
  background: transparent;
  cursor: pointer;
  padding: 0;
  color: #888;
}
</style>
