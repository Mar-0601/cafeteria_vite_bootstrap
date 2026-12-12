
<script setup>
import NavBar from './components/NavBar.vue'
import Carrusel from './components/Carrusel.vue'
import Carta from './components/Carta.vue'
import Horario from './components/Horario.vue'
import PieDePagina from './components/PieDePagina.vue'
</script>

<template>
  <NavBar />
  <Carrusel />
  <Carta />
  <Horario />
  <PieDePagina />

  <main class="pt-5">
    <section id="inicio" class="container py-5">
      <h1>Bienvenidos a Café de Barrio</h1>
      <p>Un rincón para disfrutar del buen café y de los pequeños momentos.</p>
    </section>
  </main>
</template>
