
# ☕ Café de Barrio

Página web de una cafetería de barrio desarrollada con Vue 3 y Bootstrap 5.

## Descripción

El proyecto consiste en una página web de una cafetería ficticia, con un diseño cálido y acogedor.

La web permite consultar los productos de la carta, filtrar por categorías, conocer los horarios de apertura y consultar la información de contacto.

## Tecnologías utilizadas

- Vue 3
- JavaScript
- Bootstrap 5
- HTML5
- CSS3
- Vite

## Funcionalidades

- Barra de navegación fija.
- Carrusel de imágenes con tres fotografías.
- Carta de productos generada dinámicamente con `v-for`.
- Componentes reutilizables mediante props.
- Etiquetas para productos nuevos y veganos.
- Filtros por categorías: bebidas, dulces y salados.
- Precios formateados en euros con `Intl.NumberFormat`.
- Tabla de horarios.
- Apartado de contacto con mapa.
- Diseño responsive para móvil, tablet y escritorio.

## Estructura del proyecto

```text
cafeteria/
├── public/
├── src/
│   ├── components/
│   │   ├── NavBar.vue
│   │   ├── Carrusel.vue
│   │   ├── Carta.vue
│   │   ├── Producto.vue
│   │   ├── Horario.vue
│   │   └── PieDePagina.vue
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
└── README.md
```

## Instalación y ejecución

Clonar el repositorio:

```bash
git clone URL_DEL_REPOSITORIO
```

Entrar en la carpeta:

```bash
cd cafeteria-vue-bootstrap
```

Instalar dependencias:

```bash
npm install
```

Iniciar el servidor de desarrollo:

```bash
npm run dev
```

## Autoría

Proyecto realizado como actividad formativa del ciclo de Desarrollo de Aplicaciones Web (DAW).
