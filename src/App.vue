<script setup>
import { ref, reactive } from "vue";

//Variable pour la quantité
const quantity = ref(1);

//Variable pour le texte
const itemName = ref("");

//Liste réactive des items
const items = reactive([]);

//Fonction pour ajouter un item
function addItem() {
  //Créer un objet
  const newItem = {
    id: crypto.randomUUID(),    // Identifiant unique
    name: itemName.value,       // Texte saisi
    quantity: quantity.value    // Quantité choisie
  };

  //Ajouter dans la liste
  items.push(newItem);

  //Reset du texte et de la quantité
  itemName.value = "";
  quantity.value = 1;
}

//Fonction fléchée ajoute ou enlève une quantité
const increment = () => quantity.value++;
const decrement = () => quantity.value--;
</script>


<template>

  <!-- Formulaire : input + bouton Ajouter -->
  <div class="container mt-5 d-flex align-items-center gap-3">

    <!-- Champ texte pour écrire l'article -->
    <input
      type="text"
      class="form-control w-50"
      placeholder="Article"
      v-model="itemName"
    />

    <!-- Bouton Ajouter -->
    <button class="btn btn-primary" @click="addItem">
      Ajouter
    </button>

  </div>

  <!-- Aligner texte et bouton -->
  <div class="container mt-5 d-flex align-items-center gap-4">

    <!-- Bouton '-' -->
    <button class="btn btn-secondary btn-sm fs-3" @click="decrement">
      <i class="fas fa-minus"></i>
    </button>

    <!-- Affichage de la quantité -->
    <span class="fs-3">{{ quantity }}</span>

    <!-- Bouton '+' -->
    <button class="btn btn-secondary btn-sm fs-3" @click="increment">
      <i class="fas fa-plus"></i>
    </button>

  </div>

  <!-- Liste des items ajoutés -->
  <div class="container mt-4">
    <p 
      v-for="item in items" 
      :key="item.id" 
      class="fs-4"
    >
      {{ item.name }} x {{ item.quantity }}
    </p>
  </div>

</template>

<style scoped></style>

