<script setup>
import linkedin from '/src/assets/linkedin_icon.svg';
import instagram from '/src/assets/instagram_icon.svg';
import github from '/src/assets/github_icon.svg';
import cv from '/src/assets/cv_resume_icon.svg';

const title = 'Gabriel Barrientos';
const descripcion = 'Técnico Universitario en Programación – UTN';
const residencia = 'Maipú, Mendoza, Argentina';
const presentacion =
  '¡Hola! 👋 Bienvenido a mi portafolio de proyectos. Soy Gabriel Barrientos, un desarrollador web apasionado por la tecnología, con experiencia en el desarrollo de aplicaciones web y móviles, y un enfoque constante en la mejora y la innovación.';
const redesSociales = [
  {
    id: 1,
    name: 'LinkedIn',
    src: linkedin,
    url: 'https://www.linkedin.com/in/gabriel-barrientos/'
  },
  {
    id: 2,
    name: 'Instagram',
    src: instagram,
    url: 'https://www.instagram.com/gabrielbarrientos/'
  },
  {
    id: 3,
    name: 'GitHub',
    src: github,
    url: 'https://github.com/gabrielbarrientos'
  },
  {
    id: 4,
    name: 'Currículum Vitae',
    src: cv,
    url: '/src/assets/CV_Gabriel_Barrientos.pdf'
  }
];
const telefono = '+54 9 2604-474849';
</script>

<template>
  <section class="perfil">
    <div class="perfil-card">
      <h1>{{ title }}</h1>
      <h2>{{ descripcion }}</h2>
      <p class="presentacion">{{ presentacion }}</p>

      <ul class="redes">
        <li v-for="red in redesSociales" :key="red.id">
          <a :href="red.url" target="_blank" rel="noopener noreferrer">
            <img class="icono" :src="red.src" :alt="red.name" />
          </a>
        </li>
      </ul>

      <div class="contacto">
        <p class="telefono">📞 {{ telefono }}</p>
        <p class="residencia">📍 {{ residencia }}</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap");

:root {
  --fondo: #fff8f3;
  --color-principal: #ffb347;
  --color-secundario: #ff9966;
  --color-texto: #4a3f35;
  --sombra: 0 6px 18px rgba(255, 170, 100, 0.25);
}

.perfil {
  background: var(--fondo);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 4rem 1.5rem;
  min-height: 100vh;
  font-family: "Poppins", sans-serif;
  color: var(--color-texto);
}

.perfil-card {
  background: #fff;
  border-radius: 25px;
  box-shadow: var(--sombra);
  padding: 2.5rem 2rem;
  text-align: center;
  max-width: 650px;
  width: 100%;
  position: relative;
  overflow: hidden;
  animation: fadeIn 1s ease forwards;
}

.perfil-card::before {
  content: "";
  position: absolute;
  top: -40%;
  right: -40%;
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, var(--color-secundario) 0%, transparent 70%);
  opacity: 0.2;
}

h1 {
  font-size: 2.4rem;
  font-weight: 700;
  color: var(--color-secundario);
  margin-bottom: 0.5rem;
}

h2 {
  font-size: 1.2rem;
  color: var(--color-principal);
  font-weight: 500;
  margin-bottom: 1.5rem;
}

.presentacion {
  font-size: 1rem;
  line-height: 1.6;
  margin-bottom: 2rem;
  color: var(--color-texto);
}

.redes {
  display: flex;
  justify-content: center;
  gap: 1rem;
  list-style: none;
  margin-bottom: 2rem;
  padding: 0;
}

.icono {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  background: #fff7ef;
  padding: 8px;
  box-shadow: 0 4px 15px rgba(255, 153, 102, 0.35);
  transition: all 0.3s ease;
}

.icono:hover {
  transform: scale(1.15);
  background: linear-gradient(135deg, var(--color-principal), var(--color-secundario));
  box-shadow: 0 6px 20px rgba(255, 150, 90, 0.5);
}

.contacto {
  background: linear-gradient(90deg, var(--color-principal), var(--color-secundario));
  color: black;
  border-radius: 15px;
  padding: 1rem;
  margin-top: 1.5rem;
  font-size: 1rem;
  font-weight: 500;
  box-shadow: var(--sombra);
}

.telefono,
.residencia {
  margin: 0.3rem 0;
}

/* Animaciones suaves */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive */
@media (max-width: 600px) {
  h1 {
    font-size: 2rem;
  }
  h2 {
    font-size: 1rem;
  }
  .presentacion {
    font-size: 0.95rem;
  }
  .icono {
    width: 40px;
    height: 40px;
  }
}
</style>
