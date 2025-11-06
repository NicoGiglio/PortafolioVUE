<script setup>
import { ref } from 'vue';
import qa1 from '/src/assets/qa1.svg';
import qa2 from '/src/assets/qa2.svg';
import qa3 from '/src/assets/qa3.svg';
import qa4 from '/src/assets/qa4.svg';

const titulo='QA Analyst';
const experiencias = ref([
    {id:1, src: qa1, periodo: 'Marzo 2023 - Mayo 2023', descripcion: 'Prácticas profesionales de Testing en el bootcamp "QArmy". Tareas de desarrollo de Casos de Prueba, Pruebas Manuales Funcionales, de APIs y Base de Datos'},
    {id:2, src: qa2, periodo: 'Septiembre 2023 - Noviembre 2023', descripcion: 'Desarrollo de un MVP en bootcamp de 5 semanas "No Country". Tareas de desarrollo de Casos de Uso, UX y UI'},
    {id:3, src: qa3, periodo: 'Abril 2024 - Actualidad', descripcion: 'Trabajo bajo modalidad contractor en UpWork. Tareas de Manual Testing para cliente extranjero del sector de e-commerce y marketing'},
    {id:4, src: qa4, periodo: 'Marzo 2025 - Actualidad', descripcion: 'Trabajo en la empresa OfficeCore como QA Analyst. Tareas de Análisis de Historias de Usuario, Testing Manual de funcionalidades e integraciones Web y Mobile.'}
]);
</script>

<template>
    <div class ="card">
        <h3 class="titulo">{{ titulo }}</h3><br>
        <ul class="listado">
            <li class="item" v-for="experiencia in experiencias" :key="experiencia.id">
                <img class="imagen-svg" :src="experiencia.src" width="45rem" :alt="experiencia.descripcion">
                <div class="texto">
                    <div class="periodo">{{ experiencia.periodo }}</div>
                    <p class="descripcion">{{ experiencia.descripcion }}</p>
                </div>
            </li>
        </ul>
    </div>
</template>

<style scoped>
.card{
    display: flex;
    flex-direction: column;
    padding: 2rem;
    background-color: rgb(28, 41, 52);
    border-radius: 15px;
}

.periodo {
    display: flex;
    font-weight: 700;
    color: burlywood;
}

.titulo {
    font-size: 1.5rem;
    color: coral;
}

.listado {
    display: flex;
    flex-direction: column;
}

.item{
    align-items: center;
    display: flex;
    padding: 1rem;
    gap: 1.5rem;
}

.texto{
    display: flex;
    flex-direction: column;
}

.descripcion{
    margin: 0.25rem 0 0 0;
    line-height: 1.35;
}
</style>