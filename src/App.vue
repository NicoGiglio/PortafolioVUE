<script setup>
import NavBar from './components/NavBar.vue';
import DatosPersonales from './components/DatosPersonales.vue';
import EducacionCursos from './components/EducacionCursos.vue';
import ExperienciaLaboral from './components/ExperienciaLaboral.vue';
import ProyectosComponente from './components/ProyectosComponente.vue';
import HabilidadesComponente from './components/HabilidadesComponente.vue';
import InteresesComponente from './components/InteresesComponente.vue'
</script>

<template>
  <header>
    <!-- Barra de Navegación -->
    <NavBar />
    <!-- Componente Datos Personales -->
    <DatosPersonales />
  </header>
  <main>
    <!--El estilo css de section se encuentra en base.css-->
    <section id="educacion"><h2>Educación - Cursos</h2></section>
    <!-- Componente Educacion y Cursos -->
    <EducacionCursos />    
    <section id="experiencia"><h2>Experiencia</h2></section>
    <!-- Componente Experiencia Laboral -->
    <ExperienciaLaboral />
    <section id="proyectos"><h2>Proyectos</h2></section>
    <!-- Componente Proyectos -->
     <ProyectosComponente />
    <section id="habilidades"><h2>Habilidades</h2></section>
    <!-- Componente Habilidades-->
     <HabilidadesComponente />
    <section id="intereses"><h2>Intereses</h2></section>
    <InteresesComponente />
  </main>  
  <footer>
  <a href="stop">Inicio</a>
  <p> © 2025 Nicolás Giglio - Portafolio WEB</p>
</footer>
</template>


<style scoped>
footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2rem;
  font-size: 1.3rem;
}
</style>
