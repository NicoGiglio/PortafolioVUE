<script setup>
import { ref } from 'vue';
const navegacion= ref([
    { id:1, nombre: 'Educación', enlace: '#educacion' },
    { id:2, nombre: 'Experiencia', enlace: '#experiencia' },
    { id:3, nombre: 'Proyectos', enlace: '#proyectos' },
    { id:4, nombre: 'Habilidades', enlace: '#habilidades' },
    { id:5, nombre: 'Intereses', enlace: '#intereses' },
]);
</script>
<template>
    <header class="navbar">
        <nav class="navbar-menu">
            <ul class="nav-list">
                <a v-for="nav in navegacion" :key="nav.nombre" :href="nav.enlace" class="navbar-item">{{ nav.nombre }}</a>
            </ul>
        </nav>
    </header>
</template>

<style scoped>
    .navbar {
        background-color: var(--vt-c-indigo);
        color: #fff;
        padding: 0.5rem 1rem;
        width: 100%;
    }
    .navbar-menu {
        display: flex;
        justify-content: flex-end;
        width: 100%;
    }
    .nav-list {
        list-style: none;
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
        margin: 0;
        padding: 0;
        width: 100%;
    }
    .navbar-item {
        color: #fff;
        text-decoration: none;
        padding: 5px 10px;
        border: 1px solid hsla(160, 100%, 37%, 0.2);
        border-radius: 5px;
        transition: 0.4s;
    }
    .navbar-item:hover {
        background-color: hsla(160, 100%, 37%, 0.2);
    }

    @media (max-width: 550px) {
        .nav-list {
            flex-direction: column;
        }
        .navbar-item {
            width: 100%;
            text-align: center;
        }
    }
</style>
