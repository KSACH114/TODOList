<template>
    <div>
        <input class="input-add" autofocus type="text" placeholder="接下来做什么 按Enter添加" v-model="item"
            @keyup.enter="addTodo">
    </div>
    <div class="nav">
        <button :class="{ active: currentFilter === 'all' }" @click="filterTodos('all')">全部</button>
        <button :class="{ active: currentFilter === 'pending' }" @click="filterTodos('pending')">待办</button>
        <button :class="{ active: currentFilter === 'completed' }" @click="filterTodos('completed')">已办</button>
    </div>

    <div>
        <ul class="todo-list">

            <li v-for="(item, index) in filteredTodos" :key="index">
                <input class="checkbox" type="checkbox" v-model="item.completed" />
                <span class="index">{{ index + 1 }}</span>
                <span class="text" :class="{ completed: item.completed }">{{ item.text }}</span>
            </li>
        </ul>
    </div>

</template>

<script>
import { ref } from 'vue'

export default {
    data() {
        return {
            // 输入框内容
            item: "",
            // 当前筛选状态
            currentFilter: 'all',
            // 待办事项列表
            todos: [
                // { text: '1111', completed: false },
                // { text: '2222', completed: false },
            ],
        }
    },


    methods: {
        addTodo() {
            // 空字符校验
            if (this.item.trim() === '') {
                return
            }

            this.todos.push({ text: this.item, completed: false })
            // 清空输入框内容
            this.item = ''
        },
        filterTodos(status) {
            this.currentFilter = status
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
/* 精致度调优：比例重塑 + 悬浮融合 */

/* 1. 输入框：更精简的比例 */
.input-add {
    display: block;
    width: 320px;
    /* 固定宽度，更有控制感 */
    height: 40px;
    /* 减小高度，显得干练 */
    margin: 0 auto 35px auto;
    padding: 0 20px;
    background: rgba(255, 255, 255, 0.85);
    backdrop-filter: blur(12px);

    border: 1px solid rgba(0, 189, 126, 0.25);
    border-radius: 999px;
    box-shadow:
        inset 0 1px 2px rgba(0, 0, 0, 0.05),
        0 8px 20px rgba(0, 0, 0, 0.03);

    font-size: 13px;
    color: #2c3e50;
    outline: none;
    transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
}

.input-add:focus {
    width: 340px;
    border-color: #00bd7e;
    background: #fff;
    box-shadow:
        0 0 0 3px rgba(0, 189, 126, 0.1),
        0 10px 25px rgba(63, 255, 191, 0.3);
}

/* 2. 过滤器按钮组：漂浮在容器正上方 */
.nav {
    display: flex;
    justify-content: center;
    gap: 6px;
    /* 缩减间距，更整体 */
    position: relative;
    z-index: 100;
    margin-bottom: -16px;
    /* 恰好压在容器线上 */
}

button {
    line-height: 22.3px;
    background: rgba(255, 255, 255, 0.4);
    backdrop-filter: blur(5px);
    color: #888;
    font-size: 11px;
    font-weight: 600;
    cursor: pointer;
    width: 58px;
    height: 28px;
    border-radius: 999px;
    border: 1px solid rgba(0, 0, 0, 0.05);
    box-shadow: none;
    transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
}

button:hover {
    background: rgba(255, 255, 255, 0.8);
    color: #00bd7e;
    transform: translateY(-2px);
}

button.active {
    background-color: #00bd7e;
    color: white;
    border-color: transparent;
    transform: translateY(-4px);
    box-shadow: 0 8px 20px #3fffbf;
}

/* 3. 列表主体：像艺术品一样的容器 */
.todo-list {
    overflow-y: auto;
    width: 380px;
    /* 容器宽度 */
    height: 340px;
    /* 固定高度，保持小巧 */
    margin: 0 auto;
    padding: 28px 8px 12px 8px;
    /* 顶部留白缩减 */

    background: linear-gradient(160deg,
            rgba(255, 255, 255, 0.7) 0%,
            rgba(255, 255, 255, 0.4) 100%);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);

    border-radius: 28px;
    border: 1px solid rgba(255, 255, 255, 0.7);
    box-shadow:
        0 15px 45px rgba(0, 0, 0, 0.05),
        inset 0 0 15px rgba(255, 255, 255, 0.4);

    transition: all 0.5s ease;
}

/* 4. 列表项：更细腻的行间距 */
.todo-list li {
    list-style: none;
    display: flex;
    align-items: center;
    padding: 10px 18px;
    margin: 4px 6px;
    border-radius: 999px;
    transition: all 0.2s ease;
}

.todo-list li:hover {
    background: rgba(255, 255, 255, 0.7);
    transform: scale(1.01) translateX(4px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.02);
}

.checkbox {
    width: 16px;
    height: 16px;
    margin-right: 12px;
    accent-color: #00bd7e;
}

.todo-list .index {
    color: #00bd7e;
    font-size: 10px;
    font-weight: 900;
    min-width: 20px;
    opacity: 0.4;
}

.todo-list .text {
    flex: 1;
    color: #34495e;
    font-size: 13px;
    font-weight: 500;
}

.todo-list .text.completed {
    text-decoration: line-through;
    color: #bdc3c7;
    opacity: 0.7;
}

/* 5. 滚动条：极致简约 */
.todo-list::-webkit-scrollbar {
    width: 3px;
}

.todo-list::-webkit-scrollbar-thumb {
    background: rgba(0, 189, 126, 0.15);
    border-radius: 10px;
}

@media (prefers-color-scheme: dark) {

    .input-add {
        background: rgba(30, 33, 40, 0.9);
        border: 1px solid rgba(0, 189, 126, 0.35);
        color: #e8eaed;
        box-shadow:
            inset 0 1px 3px rgba(0, 0, 0, 0.4),
            0 4px 15px rgba(0, 0, 0, 0.3);
    }

    .input-add:focus {
        background: rgba(35, 40, 50, 1);
        border-color: #00bd7e;
        box-shadow:
            0 0 0 3px rgba(0, 189, 126, 0.15),
            0 6px 25px rgba(63, 255, 191, 0.15);
    }

    button {
        background: rgba(255, 255, 255, 0.05);
        color: #666;
        border-color: rgba(255, 255, 255, 0.1);
    }

    button:hover {
        background: rgba(255, 255, 255, 0.1);
        color: #00bd7e;
    }

    button.active {
        background-color: #00bd7e;
        color: #ffffff;
        box-shadow: 0 0 25px rgba(63, 255, 191, 0.5);
    }

    .todo-list {
        background: linear-gradient(145deg,
                rgba(25, 28, 35, 0.85) 0%,
                rgba(18, 22, 28, 0.75) 100%);
        border: 1px solid rgba(255, 255, 255, 0.08);
        box-shadow:
            0 15px 40px rgba(0, 0, 0, 0.4),
            inset 0 0 20px rgba(0, 0, 0, 0.2);
    }

    .todo-list li {
        border-radius: 999px;
    }

    .todo-list li:hover {
        background: rgba(255, 255, 255, 0.06);
        transform: scale(1.01) translateX(4px);
    }

    .todo-list .index {
        color: #00bd7e;
        opacity: 0.5;
    }

    .todo-list .text {
        color: #c9cdd1;
    }

    .todo-list .text.completed {
        color: #6b7280;
        opacity: 0.6;
    }

    .todo-list::-webkit-scrollbar-thumb {
        background: rgba(0, 189, 126, 0.25);
    }

    .todo-list::-webkit-scrollbar-track {
        background: rgba(0, 0, 0, 0.1);
    }
}
</style>