<script setup>
import container from './components/container.vue'

</script>

<template>
  <header>
    <div class="header-content">
      <h1>TODO List</h1>
      <p>一个简单的待办练习作业</p>
    </div>
  </header>

  <main>
    <container />
  </main>
</template>

<style scoped>
.header-content {
  margin-top: 80px;
  padding: 40px;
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
