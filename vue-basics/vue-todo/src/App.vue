
<template>
  <button @click="toggleForm">Toggle Form</button>

  <p>
    {{ displayForm ? 'Form is shown' : 'Form is not shown' }}
  </p>

  <div v-show="displayForm">
    <form @submit.prevent="createTodo">
      <label for="todo-description">Description</label>

      <input
        v-model="data.todoDescription"
        type="text"
        id="todo-description"
      >

      <input
        type="submit"
        :value="data.editingIndex !== null ? 'Update' : 'Create'"
      >
    </form>

    <ol>
      <li v-for="(todo, index) in data.todos" :key="index">
        <del v-if="todo.isCompleted">
          {{ todo.description }}
        </del>

        <span v-else>
          {{ todo.description }}
        </span>

        <button @click="deleteTodo(index)">Delete 🗑️</button>

        <button @click="editTodo(index)">Edit ✏️</button>

        <button
          v-if="!todo.isCompleted"
          @click="markAsComplete(index)"
        >
          Complete ✅
        </button>
      </li>
    </ol>
  </div>
</template>

<script setup>
import { reactive, ref } from "vue";

let displayForm = ref(false);

const data = reactive({
  todos: [],
  todoDescription: "",
  editingIndex: null
});

// Create or update Todo
function createTodo() {
  if (data.todoDescription.trim() === "") {
    return;
  }

  if (data.editingIndex !== null) {
    data.todos[data.editingIndex].description =
      data.todoDescription;

    data.editingIndex = null;
  } else {
    data.todos.push({
      description: data.todoDescription,
      isCompleted: false
    });
  }

  data.todoDescription = "";
}

// Edit Todo
function editTodo(index) {
  data.editingIndex = index;
  data.todoDescription = data.todos[index].description;
}

// Delete Todo
function deleteTodo(index) {
  data.todos.splice(index, 1);

  if (data.editingIndex === index) {
    data.editingIndex = null;
    data.todoDescription = "";
  } else if (data.editingIndex > index) {
    data.editingIndex--;
  }
}

// Mark Todo as complete
function markAsComplete(index) {
  data.todos[index].isCompleted = true;
}

// Show or hide form
function toggleForm() {
  displayForm.value = !displayForm.value;
}
</script>
