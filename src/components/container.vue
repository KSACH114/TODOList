<template>
    <div>
        <input class="input-text" type="text" 
        placeholder="接下来做什么 按Enter添加" 
        v-model="item" 
        @keyup.enter="addTodo">
    </div>
    <div class="nav">
        <a href="#">全部</a>
        <a href="#">待办</a>
        <a href="#">已办</a>
    </div>

    <div>
        <ul class="todo-list">

            <li v-for="(item, index) in todos" 
                :key="index">
                <input class="checkbox" type="checkbox" v-model="item.completed" />         
                <span>{{ index + 1 }}</span>
                <span>{{ item }}</span>
            </li>
        </ul>
    </div>

</template>

<script>
import { ref } from 'vue'

export default {
    data() {
        return {
            todos: ['1111', '2222'],
            item: ""
        }
    },
    
    methods: {
        addTodo() {
            // 空字符校验
            if (this.item.trim() === '') {
                return
            }
            this.todos.push(this.item)
            this.item = ''
        }
    }
}
</script>


<style scoped>
    .input-text {
        width: 100%;
        height: 50px;
        padding: 0 20px;
        border: 1px solid #bbb;
        border-radius: 12px;
        font-size: 18px;
    }
    
    .nav {
        margin: 15px 0px 5px 0px;
        display: flex;
        flex: 1;
        align-items: center;
        gap: 5px;
    }
    a {
        font-size: 18px;
        text-align: center;
        line-height: 23px;
        width: 60px;
        height: 30px;
        border-radius: 999px;
        border: 1px solid #00bd7e;
    }
    a:hover {
        height: 30px;
        margin: 0 15px;
        transform: scale(1.1);
        box-shadow: 0 0 40px #3fffbf;
    }

    .todo-list {
    margin: 20px 0;
    height: 200px;
    width: 100%;
    border: 1px solid #ccc;
    border-radius: 20px;
    }

    span {
        padding-right: 5px;
        margin-right: 10px;
        border-right: 1px solid #ccc;
        border-bottom: 1px solid #ccc;
    }

    .checkbox {
        margin-right: 10px;
    }

    li {
        list-style: none;
    }
</style>
