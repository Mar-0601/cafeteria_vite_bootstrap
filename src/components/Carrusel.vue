
<template>
  <div id="inicio" class="carousel slide" data-bs-ride="carousel">

    <!-- Indicadores -->
    <div class="carousel-indicators">
      <button
        type="button"
        data-bs-target="#inicio"
        data-bs-slide-to="0"
        class="active"
        aria-current="true"
        aria-label="Imagen 1"
      ></button>

      <button
        type="button"
        data-bs-target="#inicio"
        data-bs-slide-to="1"
        aria-label="Imagen 2"
      ></button>

      <button
        type="button"
        data-bs-target="#inicio"
        data-bs-slide-to="2"
        aria-label="Imagen 3"
      ></button>
    </div>

    <!-- Imágenes -->
    <div class="carousel-inner">

      <div class="carousel-item active">
        <img
          src="https://images.unsplash.com/photo-1445116572660-236099ec97a0?w=1400"
          class="d-block w-100"
          alt="Interior acogedor de una cafetería"
        >
        <div class="carousel-caption">
          <h2>Un café, un momento para ti</h2>
          <p>Disfruta de nuestra cafetería de barrio.</p>
        </div>
      </div>

      <div class="carousel-item">
        <img
          src="https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=1400"
          class="d-block w-100"
          alt="Taza de café recién preparado"
        >
        <div class="carousel-caption">
          <h2>Café preparado con cariño</h2>
          <p>El mejor aroma para empezar el día.</p>
        </div>
      </div>

      <div class="carousel-item">
        <img
          src="https://images.unsplash.com/photo-1509440159596-0249088772ff?w=1400"
          class="d-block w-100"
          alt="Panadería y bollería artesanal"
        >
        <div class="carousel-caption">
          <h2>Desayunos y dulces artesanales</h2>
          <p>Pequeños placeres hechos cada día.</p>
        </div>
      </div>

    </div>

    <!-- Controles -->
    <button
      class="carousel-control-prev"
      type="button"
      data-bs-target="#inicio"
      data-bs-slide="prev"
    >
      <span class="carousel-control-prev-icon"></span>
    </button>

    <button
      class="carousel-control-next"
      type="button"
      data-bs-target="#inicio"
      data-bs-slide="next"
    >
      <span class="carousel-control-next-icon"></span>
    </button>

  </div>
</template>
