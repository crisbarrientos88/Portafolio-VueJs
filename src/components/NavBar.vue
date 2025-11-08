<template>
  <nav class="navbar">
    <div class="navbar-container">
      <div class="navbar-logo">Mi Portafolio</div>
      <div class="navbar-menu">
        <ul>
          <li v-for="nav in navegacion" :key="nav.id">
            <a :href="nav.enlace" class="nav-item">{{ nav.nombre }}</a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue';

const navegacion = ref([
  { id: 1, nombre: 'Educación', enlace: '#educacion' },
  { id: 2, nombre: 'Experiencia', enlace: '#experiencia' },
  { id: 3, nombre: 'Proyectos', enlace: '#proyectos' },
  { id: 4, nombre: 'Habilidades', enlace: '#habilidades' },
  { id: 5, nombre: 'Intereses', enlace: '#intereses' },
]);
</script>

<style scoped>
/* --- ESTRUCTURA PRINCIPAL --- */
.navbar {
  background: linear-gradient(90deg, #fff6ed, #ffe2c8);
  box-shadow: 0 5px 20px rgba(90, 50, 20, 0.15);
  padding: 0.8rem 2rem;
  border-radius: 0 0 20px 20px;
  position: sticky;
  top: 0;
  z-index: 50;
}

/* Contenedor principal */
.navbar-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* --- LOGO O NOMBRE --- */
.navbar-logo {
  font-weight: 700;
  font-size: 1.3rem;
  color: #c75c30;
  letter-spacing: 1px;
}

/* --- LISTA DE NAVEGACIÓN --- */
.navbar-menu ul {
  display: flex;
  list-style: none;
  gap: 1.5rem;
  margin: 0;
  padding: 0;
}

/* Enlaces */
.nav-item {
  color: #4b3a2e;
  text-decoration: none;
  font-weight: 500;
  padding: 0.5rem 0.8rem;
  border-radius: 10px;
  transition: all 0.3s ease;
  background-color: rgba(255, 243, 230, 0.6);
  box-shadow: 0 2px 5px rgba(90, 50, 20, 0.05);
}

/* Hover cálido */
.nav-item:hover {
  background-color: #ffd8b1;
  color: #c75c30;
  transform: translateY(-2px);
}

/* --- MODO RESPONSIVE --- */
@media (max-width: 768px) {
  .navbar-container {
    flex-direction: column;
    gap: 0.5rem;
  }

  .navbar-menu ul {
    flex-direction: column;
    align-items: center;
    gap: 0.8rem;
  }

  .nav-item {
    width: 100%;
    text-align: center;
  }
}
</style>
