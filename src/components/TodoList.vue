<script setup>
import { ref } from 'vue'

const nouvelleTache = ref('')
const taches = ref([])

function ajouterTache() {
  // On vérifie que l'utilisateur n'ajoute pas une tâche vide
  if (nouvelleTache.value.trim() !== '') {
    taches.value.push(nouvelleTache.value)
    nouvelleTache.value = '' // On vide l'input
  }
}

function supprimerTache(index) {
  taches.value.splice(index, 1)
}
</script>

<template>
  <div class="todo">
    <h1>Ma Todo List</h1>

    <form @submit.prevent="ajouterTache">
      <input
        v-model="nouvelleTache"
        type="text"
        placeholder="Ajouter une tâche..."
      />
      <button type="submit">Ajouter</button>
    </form>

    <ul>
      <li v-for="(tache, index) in taches" :key="index">
        <span>{{ tache }}</span>
        <button @click="supprimerTache(index)">Supprimer</button>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.todo {
  max-width: 400px;
  margin: 0 auto;
  font-family: sans-serif;
}

form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

input {
  flex: 1;
  padding: 0.5rem;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #eee;
}
</style>