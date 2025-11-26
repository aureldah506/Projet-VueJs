<script setup lang="ts">
import { ref, computed } from 'vue'

interface Todo {
  id: number
  text: string
  done: boolean
}

const newTodoText = ref('')
const isError = ref(false) 
const todos = ref<Todo[]>([
  { id: 1, text: 'Apprendre Vue.js', done: true },
  { id: 2, text: 'Créer une Todo List', done: false },
])
let nextTodoId = 3 

const suggestions = ref([
  'Faire les courses',
  'Promener le chien',
  'Finir le rapport',
  'Appeler le client',
  'Faire du sport',
  'Lire un chapitre'
])


const progressPercentage = computed(() => {
  if (todos.value.length === 0) return 0
  const count = todos.value.filter(t => t.done).length
  return (count / todos.value.length) * 100
})

function addTodo() {
  const text = newTodoText.value.trim()
  if (text) {
    todos.value.unshift({
      id: nextTodoId++,
      text: text,
      done: false
    })
    newTodoText.value = ''
    isError.value = false
  } else {
    triggerShake()
  }
}

function triggerShake() {
  isError.value = true
  setTimeout(() => {
    isError.value = false
  }, 500) 
}

function addFromSuggestion(suggestionText: string, index: number) {
  todos.value.unshift({
    id: nextTodoId++,
    text: suggestionText,
    done: false
  })
  suggestions.value.splice(index, 1)
}

function removeTodo(id: number) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

const pendingTodos = computed(() => {
  return todos.value.filter(todo => !todo.done)
})

const completedTodos = computed(() => {
  return todos.value.filter(todo => todo.done)
})
</script>

<template>
  <div class="todo-list-container">
    
    <div class="progress-bar-container">
      <div class="progress-bar" :style="{ width: progressPercentage + '%' }"></div>
    </div>

    <h1 class="animated-title">Ma Todo Liste</h1>

    <form @submit.prevent="addTodo" class="add-form" :class="{ 'shake': isError }">
      <input
        v-model="newTodoText"
        placeholder="Ajouter une nouvelle tâche..."
        :class="{ 'input-error': isError }"
      />
      <button type="submit">Ajouter</button>
    </form>

    <transition name="slide-fade">
      <div v-if="suggestions.length > 0" class="suggestions-container">
        <h3>Suggestions</h3>
        <TransitionGroup name="staggered-pop" tag="ul" class="suggestions-list">
          <li v-for="(suggestion, index) in suggestions" :key="suggestion" class="suggestion-item">
            <span>{{ suggestion }}</span>
            <button @click="addFromSuggestion(suggestion, index)" class="add-suggestion-btn">
              <svg viewBox="0 0 24 24" width="12" height="12" stroke="currentColor" stroke-width="4" fill="none">
                <line x1="12" y1="5" x2="12" y2="19"></line>
                <line x1="5" y1="12" x2="19" y2="12"></line>
              </svg>
            </button>
          </li>
        </TransitionGroup>
      </div>
    </transition>

    <hr v-if="suggestions.length > 0" />
    
    <h2>Mes Tâches</h2>
    <TransitionGroup name="list-complete" tag="ul" class="list">
      <li v-for="todo in pendingTodos" :key="todo.id" class="todo-item">
        <label class="checkbox-wrapper">
            <input type="checkbox" v-model="todo.done" />
            <span class="checkmark"></span>
        </label>
        <span :class="{ 'done': todo.done }">{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)" class="delete-btn">X</button>
      </li>
    </TransitionGroup>

    <h2>Tâches effectuées</h2> 
    <TransitionGroup name="list-complete" tag="ul" class="list">
      <li v-for="todo in completedTodos" :key="todo.id" class="todo-item done-item">
        <label class="checkbox-wrapper">
            <input type="checkbox" v-model="todo.done" />
            <span class="checkmark"></span>
        </label>
        <span :class="{ 'done': todo.done }">{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)" class="delete-btn">X</button>
      </li>
    </TransitionGroup>

  </div>
</template>

<style scoped>


.todo-list-container {
  max-width: 500px;
  min-width: 400px;
  margin: 2rem auto;
  padding: 1.5rem; 
  border: 1px solid #e0e0e0;
  border-radius: 10px; 
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
  position: relative;
  overflow: hidden; 
  
  background: linear-gradient(-45deg, #f9f9f9, #ffffff, #f0fdf7, #e6fff4);
  background-size: 400% 400%;
  animation: gradientBG 15s ease infinite;
}

@keyframes gradientBG {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}


.progress-bar-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background-color: #eee;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #42b883, #36a473);
  transition: width 0.6s cubic-bezier(0.25, 0.8, 0.25, 1);
  box-shadow: 0 0 10px rgba(66, 184, 131, 0.5);
}


.animated-title {
  text-align: center;
  color: #2c3e50;
  margin-top: 0.5rem;
  margin-bottom: 1.5rem;
  transition: letter-spacing 0.3s ease, color 0.3s ease;
  cursor: default;
}
.animated-title:hover {
  letter-spacing: 2px;
  color: #42b883;
}


.add-form {
  display: flex;
  margin-bottom: 1rem;
}
.add-form input {
  flex-grow: 1;
  padding: 0.75rem;
  font-size: 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.8); 
  backdrop-filter: blur(2px);
  transition: all 0.3s;
}
.add-form input:focus {
  outline: none;
  border-color: #42b883;
  background: #fff;
  box-shadow: 0 0 0 4px rgba(66, 184, 131, 0.15);
}
.input-error {
  border-color: #ff4d4d !important;
  box-shadow: 0 0 0 4px rgba(255, 77, 77, 0.15) !important;
}


.shake {
  animation: shake 0.5s cubic-bezier(.36,.07,.19,.97) both;
}
@keyframes shake {
  10%, 90% { transform: translate3d(-1px, 0, 0); }
  20%, 80% { transform: translate3d(2px, 0, 0); }
  30%, 50%, 70% { transform: translate3d(-4px, 0, 0); }
  40%, 60% { transform: translate3d(4px, 0, 0); }
}

.add-form button {
  padding: 0.75rem 1.25rem;
  border: none;
  background-color: #42b883;
  color: white;
  border-radius: 6px;
  margin-left: 0.5rem;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s;
  box-shadow: 0 4px 6px rgba(66, 184, 131, 0.2);
}
.add-form button:hover {
  background-color: #36a473;
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(66, 184, 131, 0.3);
}
.add-form button:active {
  transform: scale(0.95);
}


.suggestions-container { margin-bottom: 1.5rem; }

h3 {
  font-size: 0.9rem;
  font-weight: 600;
  color: #777;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 1rem;
  padding-bottom: 5px;
  border-bottom: 1px solid rgba(0,0,0,0.05);
}

.suggestions-list {
  list-style: none;
  padding: 0;
  margin-bottom: 1rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
}

.suggestion-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.4rem 0.8rem;
  background: rgba(240, 244, 248, 0.8);
  border-radius: 20px;
  font-size: 0.9rem;
  color: #334;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  border: 1px solid transparent;
}
.suggestion-item:hover {
  background: #e4eaf1;
  transform: translateY(-3px) scale(1.05);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  border-color: #b0e0d0;
}
.add-suggestion-btn {
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: transform 0.3s ease;
  padding: 0;
}
.suggestion-item:hover .add-suggestion-btn {
    transform: rotate(90deg);
}


hr {
  border: 0;
  border-top: 1px dashed #ccc;
  margin: 1.5rem 0;
}
h2 {
  font-size: 1.2rem;
  color: #333;
  margin-top: 1.5rem;
  margin-bottom: 1rem;
}

.list {
  list-style: none;
  padding: 0;
  position: relative;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.9); 
  border-radius: 8px;
  border: 1px solid #e0e0e0;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
  margin-bottom: 0.75rem;
  transition: all 0.4s cubic-bezier(0.25, 0.8, 0.25, 1);
  backdrop-filter: blur(4px);
}

.done-item {
  background: rgba(245, 245, 245, 0.6);
  border-style: dashed;
}

.todo-item:hover {
  transform: scale(1.02);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.08);
  border-color: #42b883;
  z-index: 1;
}

.todo-item span {
  flex-grow: 1;
  color: #333;
  font-size: 1rem;
  transition: all 0.3s ease;
}
.todo-item span.done {
  color: #aaa;
  text-decoration: line-through;
  opacity: 0.7;
}


.checkbox-wrapper {
  position: relative;
  cursor: pointer;
  display: flex;
  align-items: center;
}
.checkbox-wrapper input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
}
.checkmark {
  position: relative;
  height: 22px;
  width: 22px;
  background-color: #fff;
  border: 2px solid #ccc;
  border-radius: 6px;
  transition: all 0.3s ease;
}
.checkbox-wrapper:hover .checkmark {
  border-color: #42b883;
  transform: scale(1.1);
}
.checkbox-wrapper input:checked ~ .checkmark {
  background-color: #42b883;
  border-color: #42b883;
  animation: pulse 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.checkmark:after {
  content: "";
  position: absolute;
  display: none;
  left: 7px;
  top: 3px;
  width: 5px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}
.checkbox-wrapper input:checked ~ .checkmark:after {
  display: block;
}
@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.3); }
  100% { transform: scale(1); }
}

/* --- Delete Button --- */
.delete-btn {
  background: #fff0f0;
  color: #cc0000;
  border: 1px solid #ffcccc;
  border-radius: 8px;
  width: 32px;
  height: 32px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0.6;
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  font-weight: bold;
}
.todo-item:hover .delete-btn { opacity: 1; }
.delete-btn:hover {
  background: #ff4d4d;
  color: white;
  border-color: #ff4d4d;
  transform: scale(1.2) rotate(180deg); 
}




.staggered-pop-enter-active,
.staggered-pop-leave-active {
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.staggered-pop-enter-from,
.staggered-pop-leave-to {
  opacity: 0;
  transform: scale(0.5) translateY(10px);
}


.list-complete-enter-active,
.list-complete-leave-active {
  transition: all 0.5s ease;
}
.list-complete-enter-from,
.list-complete-leave-to {
  opacity: 0;
  transform: translateX(-30px); 
}
.list-complete-leave-active {
  position: absolute;
  width: 100%;
}
.list-complete-move {
  transition: transform 0.5s ease;
}

.slide-fade-enter-active { transition: all 0.4s ease-out; }
.slide-fade-leave-active { transition: all 0.4s cubic-bezier(1, 0.5, 0.8, 1); }
.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateY(-10px);
  opacity: 0;
}
</style>