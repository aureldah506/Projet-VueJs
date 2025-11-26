<script setup lang="ts">
import { ref } from 'vue'

defineProps<{ msg: string }>()
const loggedIn = ref(true)

const isVisible = ref(true)

const test = ref(["Test1", "2", "3"])

function toggleVisibility() {
  isVisible.value = !isVisible.value
}

const nouvelItem = ref('')

function ajouterItem() {
  if (nouvelItem.value.trim() !== '') {
    test.value.push(nouvelItem.value)
    nouvelItem.value = ''
  }
}

const count = ref(0)
</script>

<template>
  <h1>{{ msg }}</h1>

  <div v-if="isVisible" class="card">
    <button type="button" @click="count++">count is {{ count }}</button>
    <p>
      Edit
      <code>components/HelloWorld.vue</code> to test HMR
    </p>
  </div>
  <div v-else>
    <a > Faux</a>
  </div>

  <div class="card">
    <input 
      v-model="nouvelItem" 
      @keydown.enter="ajouterItem" 
      placeholder="Ajouter un élément"
    />
    <button @click="ajouterItem">Ajouter</button>
  </div>


  <div v-for="(test, i) in test" :key="i">
     
    <p>{{ test }}</p>

  </div>

  


  <button @click="toggleVisibility">
      IfElse</button>



  <p>
    Check out
    <a href="https://vuejs.org/guide/quick-start.html#local" target="_blank"
      >create-vue</a
    >, the official Vue + Vite starter
  </p>
  <p>
    Learn more about IDE Support for Vue in the
    <a
      href="https://vuejs.org/guide/scaling-up/tooling.html#ide-support"
      target="_blank"
      >Vue Docs Scaling up Guide</a
    >.
  </p>
  <p class="read-the-docs">Click on the Vite and Vue logos to learn more</p>
</template>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>