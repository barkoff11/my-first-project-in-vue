<template>
  <li :class="['todo-item', { done: task.done }]">
    <input type="checkbox" :checked="task.done" @change="$emit('toggle')" />
    <span>{{ task.text }}</span>
    <button @click="$emit('remove')">Удалить</button>
  </li>
</template>

<script setup>
defineProps({
  task: {
    type: Object,
  },
})
</script>

<style scoped>
li.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #f7f7f7;
  margin-bottom: 8px;
  padding: 8px 12px;
  border-radius: 5px;
  transition: background 0.2s;
}

li.todo-item.done {
  text-decoration: line-through;
  color: #aaa;
  background: #e3e3e3;
}

input[type='checkbox'] {
  margin: 0 0 0 0;
  cursor: pointer;
}

span {
  flex: 1;
  color: #222;
  font-size: 16px;
}

button {
  background: #ff5252;
  border: none;
  color: #fff;
  padding: 4px 8px;
  border-radius: 3px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s;
  margin-left: 10px;
}

button:hover {
  background: #ff1744;
}
</style>
