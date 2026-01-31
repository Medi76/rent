<script setup>
defineProps(['marque', 'modele', 'prix', 'dispo'])
</script>

<template>
  <div class="car-voiture">
    <h3 class="card-titre">{{ marque }} {{ modele }}</h3>
    <p class="card-prix">Prix : <span>{{ prix }} Fbu/jour</span></p>
    <!-- classe dynamique : ajoute 'rouge' si indisponibe -->
    <button :class="['btn-statut', dispo?'vert' : 'rouge']">
      {{ dispo ? 'Disponible' : 'Indisponible' }}
    </button>
  </div>
</template>

<style scoped>
.car-voiture {
  border: 1px solid #ccc;
  padding: 15px;
  border-radius: 8px;
  width: 250px;
  text-align: center;
  margin: 10px auto;
}
.card-titre {
  font-size: 1.2em;
  margin-bottom: 10px;
}
.card-prix {
  font-size: 1em;
  margin-bottom: 15px;
}
.btn-statut {
  padding: 10px 15px;
  border: none;
  border-radius: 5px;
  color: white;
  cursor: default;
}
.vert {
  background-color: #42b983;
}
.rouge {
  background-color: #ff4d4f;
}
</style>
