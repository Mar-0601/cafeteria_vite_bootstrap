

<script setup>
defineProps({
  producto: Object
})

const formatoPrecio = (precio) => {
  return new Intl.NumberFormat('es-ES', {
    style: 'currency',
    currency: 'EUR'
  }).format(Number(precio))
}
</script>


<template>
  <div class="card h-100 shadow-sm border-0">

    <img
      :src="producto.imagen"
      class="card-img-top"
      :alt="producto.nombre"
    >

    <div class="card-body d-flex flex-column">

      <div class="mb-3">
        <span v-if="producto.nuevo" class="badge etiqueta-nuevo me-2">
          Nuevo
        </span>

        <span v-if="producto.vegano" class="badge etiqueta-vegano">
          Vegano
        </span>
      </div>

      <h5 class="card-title">{{ producto.nombre }}</h5>

      <p class="card-text">
        {{ producto.descripcion }}
      </p>

      <div class="mt-auto">
        <p class="precio mb-0">{{ producto.precio }} €</p>
      </div>

    </div>
  </div>
</template>
