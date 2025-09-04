<template>
  <div id="todoListPage" class="bg-half">
    <nav>
      <h1><a href="#">ONLINE TODO LIST</a></h1>
      <ul>
        <li class="todo_sm">
          <a href="#"><span>王小明的代辦</span></a>
        </li>
        <li><a @click.prevent="handleLogOut">登出</a></li>
      </ul>
    </nav>
    <div class="container todoListPage vhContainer">
      <div class="todoList_Content">
        <TodoForm @add-todo="addTodo"></TodoForm>
        <TodoList v-if="todos.length" :todos="todos" @remove-todo="removeTodo"></TodoList>
        <div v-else class="empty-content text-center">
          <p>目前尚無待辦事項</p>
          <div class="empty-img mx-auto">
            <img src="/src/assets/empty.png" alt="empty" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import TodoForm from '@/components/TodoForm.vue'
import TodoList from '@/components/TodoList.vue'
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { logout } from '@/utils/api'

const router = useRouter()

const todos = ref([
  { id: 1, content: '把冰箱發霉的檸檬拿去丟', status: false },
  { id: 2, content: '打電話叫媽媽匯款給我', status: true },
  { id: 3, content: '整理電腦資料夾', status: false },
  { id: 4, content: '繳電費水費瓦斯費', status: true },
  { id: 5, content: '約 vicky 禮拜三泡溫泉', status: false },
  { id: 6, content: '約 ada 禮拜四吃午餐', status: false },
])

const addTodo = (content) => {
  if (content.trim() !== '') {
    todos.value.push({
      id: Date.now(),
      content: content,
      status: false,
    })
  }
}

const removeTodo = (id) => {
  todos.value = todos.value.filter((t) => t.id !== id)
}

const handleLogOut = async () => {
  try {
    await logout().then((res) => alert(res.data.message))
    document.cookie = 'vue3-todolist-token=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;'
    router.push('/login')
  } catch (error) {
    alert(error.response.data.message)
  }
}
</script>
