
<script setup>
</script>

<template>
  <nav class="navbar navbar-expand-lg bg-white shadow-sm fixed-top">
    <div class="container">

      <a class="navbar-brand fw-bold" href="#inicio">
        ☕ Café de Barrio
      </a>

      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#menu"
        aria-controls="menu"
        aria-expanded="false"
        aria-label="Abrir menú"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="menu">
        <ul class="navbar-nav ms-auto">

          <li class="nav-item">
            <a class="nav-link" href="#inicio">Inicio</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#carta">Nuestra carta</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#horario">Horario</a>
          </li>

          <li class="nav-item">
            <a class="nav-link" href="#contacto">Contacto</a>
          </li>

        </ul>
      </div>

    </div>
  </nav>
</template>
