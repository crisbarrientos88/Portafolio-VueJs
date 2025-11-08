<script setup>
import { ref } from 'vue';
import proyecto1 from '/src/assets/restaurant.png';
import proyecto2 from '/src/assets/e-learning.png';
import proyecto3 from '/src/assets/blog.png';

const misProyectos = ref([
  {
    id: 1,
    src: proyecto1,
    titulo: "Página Web de Restaurante (2024)",
    descripcion:
      "Proyecto académico donde creé una web básica para un restaurante usando HTML, CSS y un poco de JavaScript. Practiqué estructura semántica, diseño adaptable y formularios simples.",
    projectoLink: "https://www.google.com.ar",
    githubLink: "https://github.com/usuario/proyecto",
  },
  {
    id: 2,
    src: proyecto2,
    titulo: "Mini Plataforma de Cursos (2024)",
    descripcion:
      "Desarrollé una plataforma sencilla para mostrar cursos en línea usando HTML y Bootstrap. Incluye listado de cursos, detalles y una página de contacto básica.",
    projectoLink: "https://www.google.com.ar",
    githubLink: "https://github.com/usuario/proyecto",
  },
  {
    id: 3,
    src: proyecto3,
    titulo: "Blog Personal (2023)",
    descripcion:
      "Creé un blog personal simple para practicar organización de contenido, maquetación con CSS y pequeños scripts para mostrar comentarios simulados.",
    projectoLink: "https://www.google.com.ar",
    githubLink: "https://github.com/usuario/proyecto",
  },
]);
</script>

<template>
  <section class="galeria">
    <ul>
      <li
        v-for="proyecto in misProyectos"
        :key="proyecto.id"
        class="proyecto"
      >
        <img :src="proyecto.src" :alt="proyecto.titulo" />
        <div class="proyecto-info">
          <h3>{{ proyecto.titulo }}</h3>
          <p>{{ proyecto.descripcion }}</p>
          <div class="proyecto-links">
            <a
              :href="proyecto.projectoLink"
              class="btn-ver-mas"
              target="_blank"
              rel="noopener noreferrer"
            >
              Ver Proyecto
            </a>
            <a
              :href="proyecto.githubLink"
              class="github-link"
              target="_blank"
              rel="noopener noreferrer"
            >
              Ver Código en GitHub
            </a>
          </div>
        </div>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.galeria {
  width: 100%;
  display: flex;
  justify-content: center;
  padding: 40px 20px;
  background: linear-gradient(-45deg, #ffedd5, #fecba1, #f8cba6, #fdf6ec);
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

ul {
  list-style: none;
  display: flex;
  flex-wrap: wrap;
  gap: 25px;
  justify-content: center;
  padding: 0;
  margin: 0;
}

.proyecto {
  display: flex;
  flex-direction: column;
  align-items: center;
  border-radius: 18px;
  overflow: hidden;
  background-color: #fffaf6;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
  max-width: 270px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.proyecto:hover {
  transform: translateY(-6px);
  box-shadow: 0 8px 22px rgba(0, 0, 0, 0.12);
}

.proyecto img {
  width: 100%;
  height: auto;
}

.proyecto-info {
  padding: 18px;
  text-align: center;
}

.proyecto-info h3 {
  margin: 8px 0;
  font-size: 1.3em;
  color: #3a2e2e;
  font-weight: 600;
}

.proyecto-info p {
  margin: 10px 0;
  font-size: 0.95em;
  color: #6b5b4b;
  line-height: 1.5;
}

.proyecto-links {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 20px;
}

.proyecto-links .btn-ver-mas {
  background-color: #f4a261;
  color: #fff;
  padding: 10px 15px;
  border-radius: 10px;
  text-decoration: none;
  font-weight: 500;
  transition: background-color 0.3s;
}

.proyecto-links .btn-ver-mas:hover {
  background-color: #e07a5f;
}

.proyecto-links .github-link {
  color: #5a3d2b;
  text-decoration: none;
  font-size: 0.9em;
}

.proyecto-links .github-link:hover {
  text-decoration: underline;
}
</style>
