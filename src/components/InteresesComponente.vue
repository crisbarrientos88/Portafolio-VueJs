<script setup>
import { ref } from 'vue';
import FondoLava from './FondoLava.vue';

// Intereses adaptados para un estudiante principiante de programación
const intereses = ref([
  'Aprender nuevas tecnologías: Me gusta investigar sobre HTML, CSS y JavaScript, e ir entendiendo cómo funcionan juntos.',
  'Desarrollo de pequeños proyectos: Disfruto creando páginas web simples y practicando con ejemplos que me ayudan a mejorar.',
  'Trabajo en equipo: Me interesa participar en proyectos grupales para aprender de otros compañeros y compartir ideas.',
  'Videojuegos y tecnología: Me inspiran los videojuegos y me interesa conocer cómo se programan y diseñan.',
  'Diseño y creatividad: Me gusta pensar en cómo hacer que una interfaz se vea clara y atractiva para el usuario.'
]);
</script>

<template>
  <div class="intereses-contenedor">
    <FondoLava />
    <div class="card-intereses">
      <h3 class="titulo">INTERESES</h3>
      <ul class="contenedor-lista">
        <li class="item" v-for="interes in intereses" :key="interes">
          <span class="bullet">•</span> {{ interes }}
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.intereses-contenedor {
  position: relative;
  display: flex;
  justify-content: center;
  margin: 2rem auto;
  max-width: 900px;
  padding: 1rem;
}

.card-intereses {
  position: relative;
  background-color: #fff3e4; /* Fondo cálido */
  padding: 2rem;
  border-radius: 20px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  width: 100%;
  z-index: 2;
}

.titulo {
  text-align: center;
  font-size: 1.8rem;
  color: #d46a38; /* Naranja cálido */
  margin-bottom: 1.5rem;
  font-weight: bold;
  letter-spacing: 1px;
}

.contenedor-lista {
  list-style: none;
  padding: 0;
  margin: 0;
  color: #3b3b3b;
  font-size: 1.1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.item {
  display: flex;
  align-items: start;
  gap: 0.6rem;
  background-color: #ffe8cc;
  border-radius: 12px;
  padding: 0.8rem 1rem;
  transition: transform 0.2s ease, box-shadow 0.3s ease;
}

.item:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 10px rgba(212, 106, 56, 0.3);
}

.bullet {
  color: #d46a38;
  font-size: 1.4rem;
}

@media (max-width: 768px) {
  .card-intereses {
    padding: 1.5rem;
  }

  .titulo {
    font-size: 1.5rem;
  }

  .contenedor-lista {
    font-size: 1rem;
  }
}
</style>
