<script setup>
    import {ref} from "vue";


    const props =   defineProps({
      todo : Object,

    })

    const emit = defineEmits(["deleteTodo" , "toggleTodo","saveEdit"])


    const isEditing = ref(false)
    const editText = ref("")

    const startEdit = (todo) => {
      editText.value = props.todo.text
      isEditing.value = true
    }

    const saveEdit = () => {
      emit("saveEdit" , {
        id : props.todo.id,
        text: editText.value
      })
      isEditing.value = false
   }


</script>

<template>


    <div class="alert d-flex justify-content-between align-items-center fade show my-3"
         :class="todo.done ? 'alert-success' : 'alert-warning'" role="alert">
          <div class="container">
            <span v-if="!isEditing" :class="{done : todo.done}">
                  {{todo.text}}
            </span>
            <input v-else v-model="editText"  @keyup.enter="saveEdit">

          </div>
        <div class="d-flex align-items-center ">
          <button v-if="!isEditing" style="border-radius: 10px;" type="button" class="btn btn-sm btn-outline-primary me-2" @click="emit ('toggleTodo',todo.id)"><i class="bi bi-check-lg"></i></button>


          <button  v-if="!isEditing" style="border-radius: 10px;" type="button" class=" btn-sm me-2"  aria-label="Close"
                                          @click="emit('deleteTodo',todo.id)"><i class="bi bi-trash"></i></button>

          <button v-if="!isEditing" @click="startEdit" style="border-radius: 10px;"><i class="bi bi-pencil"></i></button>
          <button v-if="isEditing" @click="saveEdit" style="border-radius: 10px;"><i class="bi bi-check"></i></button>

        </div>

    </div>

</template>

<style scoped>

.done{
  text-decoration: line-through;

}

</style>
