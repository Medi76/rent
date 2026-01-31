<script setup>
import HomePage from './components/HomePage.vue'
// const cars = [
//   { marque: 'Toyota', modele: 'Corolla', prix: 50000, dispo: true },
//   { marque: 'Honda', modele: 'Civic', prix: 55000, dispo: false },
//   { marque: 'Ford', modele: 'Focus', prix: 52000, dispo: true },
// ]

</script>

<template>
 <div class="app">
  <h1>Application de Location de Voitures</h1>
  <div class="grille">
    <!-- <HomePage 
      v-for="(car, index) in cars" 
      :key="index"
      :marque="car.marque" 
      :modele="car.modele" 
      :prix="car.prix" 
      :dispo="car.dispo" 
    />    -->
    <HomePage 
      marque="Toyota" 
      modele="Corolla" 
      prix="50000" 
      :dispo="true"
    />
    <HomePage 
      marque="Tesla" 
      modele="Model S" 
      prix="100000" 
      :dispo="false"
    />
    <HomePage 
    marque="BMW" 
      modele="X5" 
      prix="80000" 
      :dispo="true"
    />
    <HomePage 
      marque="Toyota" 
      modele="RAV4" 
      prix="50000" 
      :dispo="true"
    />

    
  </div>
 </div>
</template>

<style scoped>
.container {
  font-family: sans-serif;
  text-align: center;
  margin-top: 50px;
}
.card {
  border: 1px solid #42b983;
  padding: 20px;
  border-radius: 8px;
  margin: 20px auto;
  width: 300px;
}
button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  border-radius: 4px;
}
input {
  padding: 8px;
  width: 250px;
}


</style>
