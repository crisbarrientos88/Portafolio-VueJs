<script setup>
import img1 from '/src/components/icons/js.svg';
import img2 from '/src/components/icons/python.svg';
import img3 from '/src/components/icons/html-css.svg';
import img4 from '/src/components/icons/java.svg';
import img5 from '/src/components/icons/sql.svg';
import img6 from '/src/components/icons/bootstrap.svg';
import img7 from '/src/components/icons/git.svg';
import img8 from '/src/components/icons/figma.svg';
import img9 from '/src/components/icons/visual.svg';
import img10 from '/src/components/icons/mysql.svg';
import img11 from '/src/components/icons/arg.svg';
import img12 from '/src/components/icons/eeuu.svg';

import { ref } from 'vue';

const habilidades = ref([
  {
    id: 1,
    nombre: 'Lenguajes de Programación',
    habilidades: [
      { id: 1, nombre: 'HTML / CSS', nivel: 'Intermedio', icono: img3 },
      { id: 2, nombre: 'JavaScript', nivel: 'Básico', icono: img1 },
      { id: 3, nombre: 'Python', nivel: 'Básico', icono: img2 },
      { id: 4, nombre: 'Java', nivel: 'Básico', icono: img4 },
    ],
  },
  {
    id: 2,
    nombre: 'Herramientas y Librerías',
    habilidades: [
      { id: 1, nombre: 'Bootstrap', nivel: 'Intermedio', icono: img6 },
      { id: 2, nombre: 'Git / GitHub', nivel: 'Básico', icono: img7 },
      { id: 3, nombre: 'Visual Studio Code', nivel: 'Intermedio', icono: img9 },
      { id: 4, nombre: 'Figma', nivel: 'Básico', icono: img8 },
    ],
  },
  {
    id: 3,
    nombre: 'Bases de Datos',
    habilidades: [
      { id: 1, nombre: 'MySQL', nivel: 'Básico', icono: img10 },
      { id: 2, nombre: 'SQL', nivel: 'Básico', icono: img5 },
    ],
  },
  {
    id: 4,
    nombre: 'Idiomas',
    habilidades: [
      { id: 1, nombre: 'Español', nivel: 'Nativo', icono: img11 },
      { id: 2, nombre: 'Inglés', nivel: 'Intermedio (B1)', icono: img12 },
    ],
  },
]);
</script>

<template>
  <div class="skills-contenedor">
    <div v-for="categoria in habilidades" :key="categoria.id" class="skills-categoria">
      <h3>{{ categoria.nombre }}</h3>
      <ul class="skills">
        <li v-for="skill in categoria.habilidades" :key="skill.id" class="skill">
          <img :src="skill.icono" :alt="skill.nombre" />
          <span>{{ skill.nombre }}: {{ skill.nivel }}</span>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.skills-contenedor {
  padding: 2rem;
  background: linear-gradient(-45deg, #fef6e4, #faedcd, #fde2c6, #f9dcc4);
  background-size: 400% 400%;
  animation: gradient 15s ease infinite;
}

@keyframes gradient {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

.skills-categoria {
  margin-bottom: 2rem;
  text-align: center;
}

.skills-categoria h3 {
  font-size: 1.5em;
  color: #6b3e26;
  font-weight: bold;
  margin-bottom: 1rem;
}

.skills {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
}

.skill {
  display: flex;
  align-items: center;
  gap: 10px;
  background-color: #fffaf5;
  padding: 0.6rem 1rem;
  border-radius: 12px;
  box-shadow: 0px 4px 10px rgba(180, 110, 60, 0.2);
  flex: 1 1 200px;
  max-width: 240px;
  transition: all 0.3s ease;
}

.skill:hover {
  transform: translateY(-5px);
  box-shadow: 0px 6px 15px rgba(180, 110, 60, 0.35);
}

.skill img {
  width: 35px;
  height: 35px;
}

.skill span {
  font-size: 1em;
  color: #4a4a4a;
  font-weight: 500;
}

@media (max-width: 768px) {
  .skills-categoria h3 {
    font-size: 1.3em;
  }

  .skill {
    flex: 1 1 150px;
    max-width: 200px;
  }
}
</style>
