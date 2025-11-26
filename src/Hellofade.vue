<script setup lang="ts">
import { ref } from 'vue'

// Définit la "forme" d'un objet todo
interface Todo {
  id: number
  text: string
  done: boolean
}

// Un 'ref' pour stocker ce que l'utilisateur tape
const newTodoText = ref('')

// Un 'ref' pour stocker la liste de toutes les tâches
const todos = ref<Todo[]>([
  { id: 1, text: 'Apprendre Vue.js', done: true },
  { id: 2, text: 'Créer une Todo List', done: false },
  { id: 3, text: 'Ajouter des transitions', done: false },
])

// Un compteur simple pour donner un ID unique à chaque nouvelle tâche
let nextTodoId = 4

function addTodo() {
  const text = newTodoText.value.trim() // Enlève les espaces vides
  if (text) {
    // Ajoute la nouvelle tâche au tableau
    todos.value.push({
      id: nextTodoId++,
      text: text,
      done: false
    })
    // Réinitialise le champ de saisie
    newTodoText.value = ''
  }
}

function removeTodo(id: number) {
  // Recrée le tableau sans l'élément à supprimer
  todos.value = todos.value.filter(todo => todo.id !== id)
}
</script>

<template>
  <div class="todo-list">
    <h1>Ma Todo Liste</h1>

    <form @submit.prevent="addTodo" class="add-form">
      <input
        v-model="newTodoText"
        placeholder="Ajouter une nouvelle tâche..."
      />
      <button type="submit">Ajouter</button>
    </form>

    <TransitionGroup name="fade" tag="ul" class="list">
      <li v-for="todo in todos" :key="todo.id" class="todo-item">
        
        <input type="checkbox" v-model="todo.done" />

        <span :class="{ 'done': todo.done }">
          {{ todo.text }}
        </span>

        <button @click="removeTodo(todo.id)" class="delete-btn">X</button>
      </li>
    </TransitionGroup>
  </div>
</template>

<style scoped>
/* Style général de la liste */
.todo-list {
  max-width: 500px;
  margin: 2rem auto;
  padding: 1rem;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #42b883; /* Vert Vue.js */
}

/* Style du formulaire d'ajout */
.add-form {
  display: flex;
  margin-bottom: 1rem;
}
.add-form input {
  flex-grow: 1;
  padding: 0.5rem;
  font-size: 1rem;
  border: 1px solid #ddd;
  border-radius: 4px;
}
.add-form button {
  padding: 0.5rem 1rem;
  border: none;
  background-color: #42b883;
  color: white;
  border-radius: 4px;
  margin-left: 0.5rem;
  cursor: pointer;
}

/* Style de la liste et des items */
.list {
  list-style: none;
  padding: 0;
  /* Requis pour que l'animation de suppression fonctionne bien */
  position: relative; 
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem;
  border-bottom: 1px solid #f0f0f0;
}

.todo-item span {
  flex-grow: 1;
  /* LA TRANSITION POUR LE STYLE "FAIT" / "PAS FAIT"
    On dit au navigateur d'animer les changements de couleur et de text-decoration
    sur une durée de 0.4 secondes.
  */
  transition: color 0.4s ease, text-decoration 0.4s ease;
}

/* LE STYLE "FAIT"
  C'est ce qui est appliqué quand la classe '.done' est ajoutée.
*/
.todo-item span.done {
  color: #888;
  text-decoration: line-through;
  font-style: italic;
}

.delete-btn {
  background: #ff4d4d;
  color: white;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  cursor: pointer;
  opacity: 0.5; /* Bouton discret par défaut */
  transition: opacity 0.2s;
}
.todo-item:hover .delete-btn {
  opacity: 1; /* Apparaît au survol */
}


/* LES TRANSITIONS "FADE" (POUR <TransitionGroup>)
  Ces classes sont automatiquement ajoutées et supprimées par Vue
  grâce à 'name="fade"'
*/

/* 1. Apparition (Enter) */
.fade-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
.fade-enter-active {
  transition: all 0.5s ease;
}
.fade-enter-to {
  opacity: 1;
  transform: translateY(0);
}

/* 2. Disparition (Leave) */
.fade-leave-from {
  opacity: 1;
  transform: translateY(0);
}
.fade-leave-active {
  transition: all 0.5s ease;
  /* Position absolute pour que l'élément sorte du flux
     et que les autres items remontent fluidement */
  position: absolute; 
}
.fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

/* 3. Mouvement (quand la liste est triée ou filtrée) */
.fade-move {
  transition: transform 0.5s ease;
}
</style>