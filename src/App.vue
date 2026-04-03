<script setup>
import container from './components/container.vue'

</script>

<template>
  <header>
    <h1>TODO List</h1>
    <p>一个简单的待办练习作业</p>
  </header>

  <main>
    <container />
  </main>
</template>

<style scoped>

header {
    margin-bottom: 20px;
}

h1 {
    text-align: center;
}

p {
    text-align: center;
    font-size: 14px;
    color: #999;
}

</style>
