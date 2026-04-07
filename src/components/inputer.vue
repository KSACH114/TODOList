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
}
</style>
