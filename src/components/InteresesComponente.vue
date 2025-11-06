<script setup>
import { ref } from 'vue';
import FondoLava from './FondoCuadros.vue'
//Arreglo con ref para que se pueda reactivar el cambio de los intereses.
const intereses = ref([
    'Desarrollo de framewoks y librerías de automatización de pruebas, integrando IA en los procesos, para optimizar la generación de casos de prueba y la detección de errores.',
    'Participacion en comunidades tecnológicas, aprendiendo constantemente nuevas habilidades, y adquiriendo herramientas para mejorar mi desempeño profesional y personal.',
    'Música y producción musical, explorando estilos y tocando diversos instrumentos, así como el trabajo con software musical',
    'Eventos sociales con amigos y familiares, cocinar y disfrutar de buenos maridajes de comida y vino.'
]);
</script>

<template>
    <div class="intereses-contenedor">
        <FondoLava />
        <ul class="contenedor-lista">
            <li class="item" v-for="interes in intereses" :key="interes">
                {{ interes }}
            </li>
        </ul>
    </div>

  <!--   <div class="intereses-contenedor">
        <ul class="contenedor-lista">
            <li class="item">
                Desarrollo de framewoks y librerías de automatización de pruebas, integrando IA en los procesos
                para optimizar la generación de casos de prueba y la detección de errores.
            </li>
            <li class="item">
                Participacion en comunidades tecnológicas, aprendiendo constantemente nuevas habilidades,
                y adquiriendo herramientas para mejorar mi desempeño profesional y personal.
            </li>
            <li class="item">
                Música y producción musical, explorando estilos y tocando diversos instrumentos, así como el
                trabajo con software musical.
            </li>
            <li class="item">
                Eventos sociales con amigos y familiares, cocinar y disfrutar de buenos maridajes de comida y vino.
            </li>        
        </ul>
    </div> -->
</template>

<style scoped>
.intereses-contenedor {
    display: flex;
    position: relative;
    margin: 0 auto;
    max-width: 85%;
    padding: 1rem;
    }

.contenedor-lista {
    list-style-type:circle;
    padding: 1rem;
    margin-bottom: .5rem;
    color: var(--vt-c-white-soft);
    font-size: 1.4rem;
    text-shadow: 3px 3px 6px rgba(0, 0, 0, 1);     
}

.item {
    margin-bottom: 1rem;
}
</style>