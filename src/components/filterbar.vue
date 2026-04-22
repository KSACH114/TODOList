<template>
    <div class="nav">
        <button :class="{ active: currentFilter === 'all' }" @click="setFilter('all')">全部</button>
        <button :class="{ active: currentFilter === 'pending' }" @click="setFilter('pending')">待办</button>
        <button :class="{ active: currentFilter === 'completed' }" @click="setFilter('completed')">已办</button>
    </div>
</template>

<script setup>
const props = defineProps({
    currentFilter: {
        type: String,
        default: 'all'
    }
})

const emit = defineEmits(['filterTodos'])

const setFilter = (status) => {
    emit('filterTodos', status)
}
</script>

<style scoped>
.nav {
    display: flex;
    justify-content: center;
    gap: 6px;
    position: relative;
    z-index: 100;
    margin-bottom: -16px;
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
    transition: all 0.4s ease-in-out;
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

@media (prefers-color-scheme: dark) {
    button {
        background: rgba(255, 255, 255, 0.05);
        color: #666;
        border-color: rgba(255, 255, 255, 0.1);
    }

    button:hover {
        background: #ffffff17;
        color: #00bd7e;
        border-color: #00bd7e37;
        
        text-shadow:  0 0 20px #00ffaa;
    }

    button.active {
        background-color: #00bd7e;
        color: #ffffff;
        box-shadow: 0 0 25px rgba(63, 255, 191, 0.5);
    }
}
</style>
