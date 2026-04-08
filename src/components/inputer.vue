<template>
    <div>
        <input class="input-add" autofocus type="text" placeholder="接下来做什么 按Enter添加" v-model="item"
            @keyup.enter="addTodo">
    </div>
</template>

<script>
export default {
    data() {
        return {
            item: ''
        }
    },
    methods: {
        addTodo() {
            // 空字符校验
            if (this.item.trim() === '') {
                return
            }
            // 通过事件通知父组件添加待办事项
            this.$emit('addTodo', this.item)
            // 清空输入框内容
            this.item = ''
        }
    }
}
</script>

<style scoped>
.input-add {
    display: block;
    width: 320px;
    height: 40px;
    margin: 0 auto 35px auto;
    padding: 0 20px;
    background: rgba(255, 255, 255, 0.85);
    backdrop-filter: blur(12px);
    border: 1.5px solid rgba(0, 189, 126, 0.25);
    border-radius: 999px;
    box-shadow:
        inset 0 1px 2px rgba(0, 0, 0, 0.05),
        0 8px 20px rgba(0, 0, 0, 0.03),
        0 0 0px rgba(0, 189, 126, 0);
    font-size: 13px;
    color: #2c3e50;
    outline: none;
    transition:
        width 0.3s ease-in-out,
        box-shadow 0.3s ease-in-out,
        background 0.3s ease-in-out,
        transform 0.3s ease-in-out;
}

/* Hover 状态：只改变阴影和微位移，不触发 width 改变 */
.input-add:hover {
    background: rgba(255, 255, 255, 0.95);
    transform: scale(1.01);
    /* 这里的阴影会基于默认状态的第3层进行平滑过渡 */
    box-shadow:
        inset 0 1px 2px rgba(0, 0, 0, 0.05),
        0 5px 15px rgba(0, 0, 0, 0.05),
        0 0 18px rgba(0, 189, 126, 0.25);
    /* 能量微亮 */
}

/* Focus 状态：能量全开 */
.input-add:focus {
    width: 340px;
    border-color: #00bd7e;
    background: #fff;
    box-shadow:
        0 0 0 3px rgba(0, 189, 126, 0.1),
        0 10px 25px rgba(63, 255, 191, 0.3),
        0 0 0px rgba(0, 189, 126, 0);
    /* 此时覆盖 hover 层 */
}

/* --- 深色模式适配 --- */
@media (prefers-color-scheme: dark) {
    .input-add {
        background: rgba(35, 38, 46, 0.9);
        border: 1px solid rgba(0, 189, 126, 0.35);
        color: #e8eaed;
        box-shadow:
            inset 0 1px 3px rgba(0, 0, 0, 0.4),
            0 4px 15px rgba(0, 0, 0, 0.3),
            0 0 0px rgba(0, 189, 126, 0);
    }

    /* 深色模式下的 Hover */
    .input-add:hover {
        background: rgba(45, 50, 60, 0.95);
        border-color: rgba(0, 189, 126, 0.6);
        box-shadow:
            0 6px 20px rgba(0, 0, 0, 0.4),
            0 0 20px rgba(0, 189, 126, 0.3);
    }

    /* 深色模式下的 Focus：确保这里不再是白色 */
    .input-add:focus {
        background: rgba(45, 50, 60, 1);
        color: #fff;
        border-color: #00bd7e;
        box-shadow:
            0 0 0 4px rgba(0, 189, 126, 0.2),
            0 12px 30px rgba(63, 255, 191, 0.2);
    }
}
</style>
