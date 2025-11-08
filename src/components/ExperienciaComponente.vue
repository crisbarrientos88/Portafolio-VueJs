<script setup>
import icono1 from '/src/assets/ventas.svg';
import icono2 from '/src/assets/ecomerce.svg';
import icono3 from '/src/assets/configuracion.svg';
import icono4 from '/src/assets/uiux.svg';
import icono5 from '/src/assets/watch.svg';

import { ref } from 'vue';
const titulo = 'Estudiante de Desarrollo Full Stack';
const fecha = 'Desde Marzo 2023 / Actualidad';
const experiencias = ref([
    { id: 1, src: icono1, parrafo: 'Desarrollé pequeños proyectos académicos utilizando HTML, CSS y JavaScript, aplicando conceptos básicos de programación web.' },
    { id: 2, src: icono2, parrafo: 'Participé en la creación de una aplicación simple para gestión de tareas junto a compañeros de la facultad, aprendiendo sobre trabajo en equipo y control de versiones con Git.' },
    { id: 3, src: icono3, parrafo: 'Aprendí a configurar entornos de desarrollo y a utilizar herramientas como Visual Studio Code, Node.js y bases de datos básicas.' },
    { id: 4, src: icono4, parrafo: 'Realicé prácticas de diseño de interfaces sencillas, buscando mejorar la experiencia del usuario mediante estructuras claras y colores armónicos.' },
    { id: 5, src: icono5, parrafo: 'Actualmente me encuentro ampliando mis conocimientos en desarrollo web full stack y realizando proyectos personales para reforzar lo aprendido.' },
]);
</script>

<template>
    <div class="card">
        <h3 class="titulo">{{ titulo.toLocaleUpperCase() }}</h3>
        <p class="fecha">{{ fecha }}</p>
        <ul class="listado">
            <li class="item" v-for="experencia in experiencias" :key="experencia.id">
                <div class="icono-container">
                    <img class="imagen-svg" :src="experencia.src" width="45rem" :alt="experencia.parrafo">
                </div>
                <p class="texto">{{ experencia.parrafo }}</p>
            </li>
        </ul>
    </div>
</template>

<style scoped>
.card {
    display: flex;
    flex-direction: column;
    padding: 2rem;
    background: linear-gradient(145deg, #fff6ed, #ffe2c8);
    border-radius: 20px;
    box-shadow: 0 8px 20px rgba(90, 50, 20, 0.15);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 25px rgba(90, 50, 20, 0.25);
}

.titulo {
    font-size: 1.7rem;
    color: #c75c30;
    font-weight: 700;
    margin-bottom: 0.5rem;
}

.fecha {
    font-size: 1rem;
    color: #a5724f;
    margin-bottom: 1.5rem;
}

.listado {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.item {
    align-items: flex-start;
    display: flex;
    gap: 1rem;
    background-color: rgba(255, 243, 230, 0.6);
    padding: 1rem;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(80, 50, 20, 0.05);
    transition: background-color 0.3s ease, transform 0.2s ease;
}

.item:hover {
    background-color: #ffd8b1;
    transform: scale(1.02);
}

.icono-container {
    background-color: #fff0e0;
    padding: 0.7rem;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.05);
}

.texto {
    color: #4b3a2e;
    font-size: 0.95rem;
    line-height: 1.4;
}
</style>
