<template>
  <div class="app">
    <h1>Vue Todo List</h1>
    <input v-model="newTask" @keyup.enter="addTask" placeholder="Введите имя задачи" />
    <TodoList :tasks="tasks" @togle="toggleTask" @remove="removeTask" />
    <p>Активных задач: {{ activeCount }}</p>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import TodoList from './components/TodoList.vue'

const newTask = ref('')
const tasks = ref(JSON.parse(localStorage.getItem('tasks')) || [])

function addTask() {
  if (newTask.value.trim()) {
    tasks.value.push({ id: Date.now(), text: newTask.value, done: false })
    newTask.value = ''
  }
}

function toggleTask(id) {
  const task = task.value.find((task) => task.id === id)
  if (task) task.done = !task.done
}

function removeTask(id) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

const activeCount = computed(() => tasks.value.filter((task) => !task.done).length)

watch(
  tasks,
  (val) => {
    localStorage.setItem('tasks', JSON.stringify(val))
  },
  { deep: true },
)
</script>

<style>
.app {
  font-family: sans-serif;
  max-width: 400px;
  margin: 50px auto;
}
input {
  width: 100%;
  padding: 8px;
  margin-bottom: 15px;
}

/* Стили для списка задач */
.todo-list {
  list-style: none;
  padding: 0;
  margin: 0 0 15px 0;
}

.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #f7f7f7;
  margin-bottom: 8px;
  padding: 8px 12px;
  border-radius: 5px;
  transition: background 0.2s;
}

.todo-item.done {
  text-decoration: line-through;
  color: #aaa;
  background: #e3e3e3;
}

.todo-item button {
  background: #ff5252;
  border: none;
  color: #fff;
  padding: 4px 8px;
  border-radius: 3px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s;
}

.todo-item button:hover {
  background: #ff1744;
}
</style>
