<template>
  <header>
    <div class="header-content">
      <h1>TODO List</h1>
      <p>一个简单的待办练习作业</p>
      <div class="todo-count-container">
        <p class="todo-count">共{{ todos.length }}条待办事项</p>
        <button class="clear-btn" @click="clearTodos">全部清空</button>
      </div>
    </div>
  </header>

  <main>
    <inputer @addTodo="addTodo" />
    <filterbar :currentFilter="currentFilter" @filterTodos="filterTodos" />
    <container :todos="filteredTodos" @deleteTodo="deleteTodo" />
  </main>
</template>

<script>
import inputer from './components/inputer.vue'
import filterbar from './components/filterbar.vue'
import container from './components/container.vue'

export default {
  components: {
    container,
    inputer,
    filterbar
  },
  data() {
    return {
      currentFilter: 'all',
      todos: []
    }
  },
  methods: {
    addTodo(item) {
      this.todos.push({ text: item, completed: false })
    },
    filterTodos(status) {
      this.currentFilter = status
    },
    deleteTodo(index) {
      this.todos.splice(index, 1)
    },
    clearTodos() {
      this.todos = []
    }
  },
  computed: {
    filteredTodos() {
      if (this.currentFilter === 'all') {
        return this.todos
      } else if (this.currentFilter === 'pending') {
        return this.todos.filter(item => !item.completed)
      } else if (this.currentFilter === 'completed') {
        return this.todos.filter(item => item.completed)
      }
    }
  }
}
</script>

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

/* --- 统计栏容器：水平居中并控制整体感 --- */
.todo-count-container {
  display: flex;
  justify-content: center;
  /* 水平居中 */
  align-items: center;
  /* 垂直对齐 */
  gap: 12px;
  /* 两个胶囊之间的精致间距 */
  margin-top: 25px;
  /* 与上方描述文字拉开距离 */
}

/* 统计文字：去掉之前的 margin，改为 flex 子元素 */
.todo-count {
  margin: 0;
  font-size: 11px;
  font-weight: 700;
  color: #00bd7e;
  letter-spacing: 0.5px;

  display: flex;
  align-items: center;
  padding: 6px 14px;
  /* 统一上下 padding 确保高度与按钮一致 */
  background: rgba(0, 189, 126, 0.05);
  border: 1px solid rgba(0, 189, 126, 0.1);
  border-radius: 999px;
  backdrop-filter: blur(4px);
  white-space: nowrap;
}

/* 清空按钮：回归小巧精致 */
.clear-btn {
  margin: 0;
  /* 移除 auto margin */
  background: rgba(255, 255, 255, 0.4);
  backdrop-filter: blur(10px);

  color: #ff5f56;
  font-size: 11px;
  font-weight: 800;
  cursor: pointer;
  padding: 6px 14px;
  /* 与左侧胶囊高度对称 */
  border-radius: 999px;
  border: 1px solid rgba(255, 95, 86, 0.2);

  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  white-space: nowrap;
}

/* 你的招牌辉光：hover 时才激活能量 */
.clear-btn:hover {
  background-color: #ff5f56;
  color: white;
  transform: translateY(-2px);
  /* 向上微浮，增加灵动感 */
  box-shadow: 0 5px 15px rgba(255, 95, 86, 0.4);
  /* 辉光微调，更聚拢 */
}

/* --- 深色模式适配微调 --- */
@media (prefers-color-scheme: dark) {
  .todo-count {
    background: rgba(0, 189, 126, 0.1);
    border-color: rgba(63, 255, 191, 0.2);
    color: #3fffbf;
  }

  .clear-btn {
    background: rgba(255, 255, 255, 0.05);
    border-color: rgba(255, 95, 86, 0.3);
  }

  .clear-btn:hover {
    box-shadow: 0 0 20px rgba(255, 95, 86, 0.5);
  }
}
</style>
