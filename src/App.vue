<script setup>
import TodoList from './components/TodoList.vue'
</script>

<template>
  <main class="app-shell">
    <TodoList />
  </main>
</template>

<style scoped>
.app-shell {
  min-height: 100vh;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem;
  box-sizing: border-box;
}
</style>
