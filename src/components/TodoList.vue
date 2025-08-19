<template>
  <ul class="todo-list">
    <TodoItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @toggle="$emit('toggle', task.id)"
      @remove="$emit('remove', task.id)"
    />
  </ul>
</template>

<script setup>
import TodoItem from './TodoItem.vue'
defineProps({
  tasks: {
    type: Array,
  },
})
</script>

<style>
.todo-list {
  list-style: none;
  padding: 0;
  margin: 0 0 15px 0;
  display: flex;
  flex-direction: column;
  gap: 0;
}
</style>
