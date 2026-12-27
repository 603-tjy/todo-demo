<template>
  <div class="container">
    <h1>待办清单</h1>
    <div class="add">
      <input v-model="inputText" @keyup.enter="addTodo" placeholder="输入待办事项">
      <button @click="addTodo">添加</button>
    </div>
    <ul>
      <li v-for="(item, index) in todoList" :key="index" :class="{ done: item.done }">
        <input type="checkbox" v-model="item.done">
        <span>{{ item.text }}</span>
        <button @click="delTodo(index)">删除</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'

const todoList = ref([])
const inputText = ref('')

onMounted(() => {
  const saved = localStorage.getItem('todos')
  todoList.value = saved ? JSON.parse(saved) : []
})

const addTodo = () => {
  if (!inputText.value.trim()) return
  todoList.value.push({ text: inputText.value, done: false })
  inputText.value = ''
}

const delTodo = (idx) => {
  todoList.value.splice(idx, 1)
}

watch(todoList, (val) => {
  localStorage.setItem('todos', JSON.stringify(val))
}, { deep: true })
</script>

<style scoped>
.container {
  width: 420px;
  margin: 3rem auto;
  font-family: sans-serif;
}

.add {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

input {
  flex: 1;
  padding: 6px;
}

button {
  padding: 6px 10px;
}

li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 0;
  border-bottom: 1px solid #eee;
}

.done span {
  text-decoration: line-through;
  color: #999;
}
</style>

