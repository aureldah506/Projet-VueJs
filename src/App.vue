<script setup>
// On importe le composant card.vue (en supposant qu'il est dans le même dossier)
// import Card from './card.vue';
// import HelloWord from './HelloWord.vue';
// import Hellofade from './Hellofade.vue'
// import { ref } from 'vue';
import Todolist from './Todolist.vue';  
</script>

<template>

    <!-- <h1>Mon Application avec des Cartes</h1>

    <Card>
      <template #header>
        Titre de ma première carte
      </template>
      
      <p>Ceci est le corps de la carte.</p>
      
      <template #footer>
        Pied de page
      </template>
    </Card>

    <Card>
      <template #header>
        Deuxième Titre
      </template>
      
      <p>On peut réutiliser le composant autant de fois qu'on veut.</p>
      
      <template #footer>
        Autre pied de page
      </template>
    </Card>
    <HelloWord msg="Bienvenue dans mon application Vue!" /> -->
    
    <!-- <Hellofade /> -->
    <Todolist />

    
  
</template>

<style scoped>

h1 {
  color: rgb(36, 0, 128);
}
main {
  font-family: sans-serif;
  text-align: center;
}
</style>