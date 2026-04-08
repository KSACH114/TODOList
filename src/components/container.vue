<template>
    <div>
        <ul class="todo-list">
            <li v-for="(item, index) in todos" :key="index">
                <input class="checkbox" type="checkbox" v-model="item.completed" />
                <span class="index">{{ index + 1 }}</span>
                <span class="text" :class="{ completed: item.completed }">{{ item.text }}</span>
                <button class="delete-btn" @click="$emit('deleteTodo', index)">删除</button>
            </li>
        </ul>
    </div>
</template>

<script>
export default {
    props: {
        todos: {
            type: Array,
            default: () => []
        }
    }
}
</script>

<style scoped>
.todo-list {
    overflow-y: auto;
    width: 380px;
    height: 340px;
    margin: 0 auto;
    padding: 28px 8px 12px 8px;
    background: linear-gradient(160deg,
            rgba(255, 255, 255, 0.7) 0%,
            rgba(255, 255, 255, 0.4) 100%);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border-radius: 48px;
    border: 1.5px solid rgba(255, 255, 255, 0.7);
    box-shadow:
        0 15px 45px rgba(0, 0, 0, 0.05),
        inset 0 0 15px rgba(255, 255, 255, 0.4);
    transition: all 0.5s ease;
}

.todo-list:hover {
    box-shadow: 0 0 20px rgba(0, 189, 126, 0.2);
}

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
    transform: scale(1.01);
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

.delete-btn {
    /* 1. 基础尺寸与比例 */
    width: 50px;
    /* 稍微调小一点，显得更精致 */
    height: 26px;
    line-height: 20px;

    /* 2. 初始状态：低调的磨砂灰 */
    background: rgba(0, 0, 0, 0.03);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(0, 0, 0, 0.1);
    /* 极细边框，不再用厚重的 2px */
    color: #999;
    /* 平时不要用绿色，避免和“全部”按钮混淆 */

    font-size: 11px;
    font-weight: 600;
    cursor: pointer;
    border-radius: 999px;

    /* 3. 动画与位移 */
    transition: all 0.3s ease-in-out;
    transform: translateX(7px);
    /* 默认往右藏一点 */
    opacity: 0.6;
    /* 平时半透明 */
}

/* 4. 悬浮态：优雅的红色觉醒 */
.delete-btn:hover {
    background-color: #ff4d4f;
    /* 柔和一点的红，比纯红更高级 */
    color: white;
    border-color: transparent;
    opacity: 1;

    /* 5. 灵魂辉光：控制扩散半径，避免色块感 */
    box-shadow: 0 0 20px rgba(255, 77, 79, 0.5);
}

.todo-list::-webkit-scrollbar {
    width: 0px;
}

.todo-list::-webkit-scrollbar-thumb {
    background: rgba(0, 189, 126, 0);
    border-radius: 10px;
}

@media (prefers-color-scheme: dark) {
    .todo-list {
        background: linear-gradient(145deg,
                rgba(25, 28, 35, 0.85) 0%,
                rgba(18, 22, 28, 0.75) 100%);
        border: 1px solid rgba(255, 255, 255, 0.08);
        box-shadow:
            0 15px 40px rgba(0, 0, 0, 0.4),
            inset 0 0 20px rgba(0, 0, 0, 0.2);
    }

    .todo-list:hover {
        box-shadow: 0 0 80px rgba(0, 189, 126, 0.4);
    }

    .todo-list li:hover {
        background: rgba(255, 255, 255, 0.06);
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

    /* 6. 深色模式适配 */
    .delete-btn {
        background: rgba(255, 255, 255, 0.05);
        border-color: rgba(255, 255, 255, 0.1);
        color: #666;
    }

    .delete-btn:hover {
        background-color: #ff4d4f;
        box-shadow: 0 0 25px rgba(255, 77, 79, 0.6);
    }
}
</style>
