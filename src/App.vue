<script setup>
    import TodoItem from "@/components/TodoItem.vue";
    import { ref , watch,onMounted } from "vue";
    import {computed} from "vue";

    const todos = ref([])

    const loadTodos = () => {
      const data = localStorage.getItem("todos")
      if (data){
        todos.value = JSON.parse(data)
      }
    }

    const saveTodos = () => {
      localStorage.setItem(
        "todos",
        JSON.stringify(todos.value)
      )
    }



    const newTodo = ref("")

    const addTodo = () => {
      if (!newTodo.value.trim()) return

      todos.value.unshift({
        id : Date.now(),
        text: newTodo.value,
        done : false
      })
      newTodo.value = ""
    }

    const deleteTodo = (id) =>{
      todos.value = todos.value.filter(
        todo => todo.id !== id
      )
    }

    const toggleTodo = (id) => {
      const todo = todos.value.find(
        todo => todo.id === id
      )
      if (!todo) return
      todo.done = !todo.done
      todos.value = [
        ...todos.value.filter(t => !t.done),
        ...todos.value.filter(t => t.done)
      ]
    }
    onMounted(() => {
      loadTodos()
    })

    const saveEdit = ({id , text}) => {
      const todo = todos.value.find(
        t => t.id === id
      )
      if (todo){
        todo.text = text
      }
    }

    const totalTodos = computed(() => {
      return todos.value.length

    })

    const completedTodos = computed(() =>{
      return todos.value.filter(
        todo => todo.done
      ).length
    })

    const activeTodos = computed(() => {
       return todos.value.filter(
        todo => !todo.done
      ).length

    })



    watch(todos, () =>{saveTodos()} , {deep:true})

</script>

<template>

  <div class="container-fluid">
    <h1 class="my-2" style="text-align: center">Todos</h1>

      <div class="container">

          <div class="container mb-3">
            <strong>Total :</strong> {{totalTodos}} <br>
            <strong>Active :</strong> {{activeTodos}} <br>
            <strong>Done :</strong>{{completedTodos}} <br>
          </div>
          <div class="input-group mb-3 mx-3">
            <span class="input-group-text" id="inputGroup-sizing-lg">Task</span>
            <input type="text" v-model="newTodo" class="form-control" aria-label="Sizing example input" aria-describedby="inputGroup-sizing-default" @keyup.enter="addTodo">
            <button type="submit" class="btn btn-primary btn-sm mx-4 addButton" @click="addTodo" >Add</button>
          </div>

          <div v-if="todos.length === 0" class="alert alert-secondary">
            No todos yet. Add your first task.
          </div>
          <div v-else>
             <TodoItem v-for="todo in todos" :key="todo.id" :todo="todo"
                    @deleteTodo="deleteTodo" @toggleTodo="toggleTodo"  @saveEdit="saveEdit" />
          </div>

      </div>

  </div>

</template>

<style scoped>


.addButton{
  border-radius: 50%;
  text-align: center;
}


</style>
