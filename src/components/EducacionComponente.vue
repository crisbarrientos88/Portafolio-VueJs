<script setup>
import { ref } from 'vue';

const educacion = ref([
  {
    fecha: '2025',
    title: 'Tecnicatura Universitaria en Programación',
    descripcion:
      'Actualmente cursando la Tecnicatura Universitaria en Programación, adquiriendo conocimientos en desarrollo de software, análisis de sistemas y programación en diversos lenguajes. Formación orientada al diseño, implementación y mantenimiento de sistemas informáticos modernos.',
    enlace: 'https://www.youtube.com/'
  },
  {
    fecha: '2022',
    title: 'Internship en Desarrollo Web',
    descripcion:
      'Realicé una pasantía en ABC Solutions, colaborando en el desarrollo y optimización de sitios web. Participé en la creación de interfaces de usuario modernas, aplicando buenas prácticas de diseño, rendimiento y accesibilidad.',
    enlace: 'http://www.direccion.com'
  },
  {
    fecha: '2020',
    title: 'Curso de Introducción a la Programación',
    descripcion:
      'Completé un curso introductorio en programación, aprendiendo los fundamentos de la lógica computacional y la sintaxis básica de lenguajes como Python y Java. Este curso marcó el inicio de mi camino en el desarrollo de software.',
    enlace: 'http://www.direccion.com'
  }
]);
</script>

<template>
  <section class="timeline">
    <h2 class="titulo">Formación Académica</h2>

    <div v-for="(item, index) in educacion" :key="index" class="card">
      <div class="card-header">
        <span class="fecha">{{ item.fecha }}</span>
        <h3 class="title">{{ item.title }}</h3>
      </div>
      <p class="descripcion">{{ item.descripcion }}</p>
      <a class="enlace" :href="item.enlace" target="_blank">Saber más →</a>
    </div>
  </section>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap");

:root {
  --color-fondo: #fff8f3;
  --color-principal: #ffb347;
  --color-secundario: #ff9966;
  --color-texto: #4a3f35;
  --sombra: 0 6px 18px rgba(255, 170, 100, 0.25);
}

.timeline {
  font-family: "Poppins", sans-serif;
  background: var(--color-fondo);
  color: var(--color-texto);
  min-height: 100vh;
  padding: 3rem 1.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.titulo {
  font-size: 2rem;
  font-weight: 700;
  color: var(--color-secundario);
  margin-bottom: 2rem;
  text-align: center;
  letter-spacing: 1px;
}

.card {
  background: white;
  border-radius: 20px;
  box-shadow: var(--sombra);
  padding: 1.8rem;
  width: min(600px, 90%);
  margin-bottom: 1.5rem;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  position: relative;
  overflow: hidden;
}

.card::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 6px;
  height: 100%;
  background: linear-gradient(180deg, var(--color-principal), var(--color-secundario));
  border-radius: 10px 0 0 10px;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(255, 153, 102, 0.35);
}

.card-header {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  margin-bottom: 1rem;
}

.fecha {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-secundario);
}

.title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--color-texto);
}

.descripcion {
  font-size: 0.95rem;
  font-weight: 400;
  color: #5c4b41;
  line-height: 1.5rem;
  margin-bottom: 1rem;
}

.enlace {
  font-size: 0.95rem;
  color: var(--color-principal);
  font-weight: 600;
  text-decoration: none;
  transition: color 0.3s ease;
}

.enlace:hover {
  color: var(--color-secundario);
}

/* Animación de entrada */
.card {
  opacity: 0;
  transform: translateY(30px);
  animation: fadeIn 0.8s ease forwards;
}

.card:nth-child(1) {
  animation-delay: 0.2s;
}
.card:nth-child(2) {
  animation-delay: 0.4s;
}
.card:nth-child(3) {
  animation-delay: 0.6s;
}

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Adaptable a móviles */
@media (max-width: 600px) {
  .titulo {
    font-size: 1.6rem;
  }
  .card {
    padding: 1.2rem;
  }
  .title {
    font-size: 1.05rem;
  }
}
</style>
