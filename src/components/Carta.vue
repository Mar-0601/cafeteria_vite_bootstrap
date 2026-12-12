
<script setup>
import { ref, computed } from 'vue'
import Producto from './Producto.vue'

// Lista de productos
const productos = [
  {
    id: 1,
    nombre: 'Café con leche',
    descripcion: 'Café espresso con leche cremosa.',
    precio: '2,00',
    imagen: 'https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=600',
    nuevo: false,
    vegano: false,
    categoria: 'bebidas'
  },
  {
    id: 2,
    nombre: 'Croissant artesanal',
    descripcion: 'Crujiente por fuera y tierno por dentro.',
    precio: '2,50',
    imagen: 'https://images.unsplash.com/photo-1555507036-ab1f4038808a?w=600',
    nuevo: true,
    vegano: false,
    categoria: 'dulces'
  },
  {
    id: 3,
    nombre: 'Tostada de aguacate',
    descripcion: 'Pan artesanal con aguacate y semillas.',
    precio: '4,50',
    imagen: 'https://images.unsplash.com/photo-1525351484163-7529414344d8?w=600',
    nuevo: false,
    vegano: true,
    categoria: 'salados'
  },
  {
    id: 4,
    nombre: 'Capuccino',
    descripcion: 'Espresso con leche y espuma.',
    precio: '2,80',
    imagen: 'https://images.unsplash.com/photo-1570968915860-54d5c301fa9f?w=600',
    nuevo: false,
    vegano: false,
    categoria: 'bebidas'
  }
]

// Categoría seleccionada
const categoriaSeleccionada = ref('todas')

// Filtrar productos
const productosFiltrados = computed(() => {
  if (categoriaSeleccionada.value === 'todas') {
    return productos
  }

  return productos.filter((producto) =>
    producto.categoria === categoriaSeleccionada.value
  )
})
</script>

<template>
  <section id="carta" class="container py-5">

    <div class="text-center mb-5">
      <h2 class="titulo-seccion">Nuestra carta</h2>
      <p>Una selección de nuestros favoritos.</p>
    </div>

    <!-- Botones de categorías -->
    <div class="d-flex justify-content-center flex-wrap gap-2 mb-4">

      <button
        class="btn"
        :class="categoriaSeleccionada === 'todas' ? 'btn-dark' : 'btn-outline-dark'"
        @click="categoriaSeleccionada = 'todas'"
      >
        Todas
      </button>

      <button
        class="btn"
        :class="categoriaSeleccionada === 'bebidas' ? 'btn-dark' : 'btn-outline-dark'"
        @click="categoriaSeleccionada = 'bebidas'"
      >
        Bebidas
      </button>

      <button
        class="btn"
        :class="categoriaSeleccionada === 'dulces' ? 'btn-dark' : 'btn-outline-dark'"
        @click="categoriaSeleccionada = 'dulces'"
      >
        Dulces
      </button>

      <button
        class="btn"
        :class="categoriaSeleccionada === 'salados' ? 'btn-dark' : 'btn-outline-dark'"
        @click="categoriaSeleccionada = 'salados'"
      >
        Salados
      </button>

    </div>

    <!-- Tarjetas de productos -->
    <div class="row g-4">

      <div
        v-for="producto in productosFiltrados"
        :key="producto.id"
        class="col-12 col-md-6 col-lg-3"
      >
        <Producto :producto="producto" />
      </div>

    </div>

  </section>
</template>
