<script setup>
import todonotes from '/src/assets/app_todonotes.png';
import winenotes from '/src/assets/app_winenotes.png';
import salesdashboard from '/src/assets/app_salesdashboard.png';
import { ref } from 'vue';
const proyectos = ref([
    {id: 1, nombre: 'ToDo Notes', descripcion: 'Aplicación simple de notas y recordatorios personales.', imagen: todonotes, enlace: 'https://nicogiglio.github.io/todonotes/',github:'https://github.com/NicoGiglio/todonotes'},
    {id: 2, nombre: 'Wine Tasting', descripcion: 'Aplicación simple para registro de notas de cata de vinos.', imagen: winenotes, enlace: 'https://nicogiglio.github.io/winenotes/',github:'https://github.com/NicoGiglio/winenotes'},
    {id: 3, nombre: 'Sales Dashboard', descripcion: 'Dashboard interactivo simple de simulación de ventas.', imagen: salesdashboard, enlace: 'https://nicogiglio.github.io/salesdashboard/',github:'https://github.com/NicoGiglio/salesdashboard'}
]);
</script>

<template>
    <div class="galeria">
        <li class="proyecto" v-for="proyecto in proyectos" :key="proyecto.id">
            <img :src="proyecto.imagen" :alt="proyecto.nombre" />
            <div class="proyecto-info">
                <h3>{{ proyecto.nombre }}</h3>
                <p>{{ proyecto.descripcion }}</p>
                <div class="proyecto-links">
                    <a :href="proyecto.enlace" class="btn-ver-mas" target="_blank" rel="noopener noreferrer">Ver Más</a>
                    <a :href="proyecto.github" class="github-link" target="_blank" rel="noopener noreferrer">GitHub</a>
                </div>          
            </div>
        </li>        
    </div>
</template>

<style scoped>

    .galeria {
        width: 100%; /* Establece el ancho al 100% del contenedor padre */
        height: 100%; /* Establece la altura al 100% del contenedor padre */
        display: flex; /* Utiliza Flexbox para el diseño */
        flex-wrap: wrap; /* Permite que los elementos se envuelvan a la siguiente línea */
        gap: 20px; /* Espacio entre los elementos */
        padding: 20px; /* Espacio interno alrededor de los elementos */
        justify-content: center;/* Centra los elementos horizontalmente */
        /* Fallback sólido para navegadores sin gradiente o por accesibilidad */
        background-color: #1C2934;
        /* Efecto Gradiente, se modifican los colores para integrarlo mejor con el estilo general del portafolio */
        background: linear-gradient(-45deg, #1C2934 0%, #063A5C 35%, #2F7AA0 70%, #6091CE 100%);
        background-size: 400% 400%; /* Tamaño del fondo para la animación */
        animation: gradient 9s ease infinite; /* Animación del gradiente de 15 segundos con repetición infinita*/        
    }
    /* Define una animmación llamada 'gradient' poara cambiar la posicion del fondo */
    @keyframes gradient {
        /* Al inicio, el fondo est´pa posicionado en el 0% horizontaal y 50% vertical */
        0% {
            background-position: 0% 50%;
        }
        /* A la mitad de la animación, el fondo se mueve al 100% horizontal y 50% vertical */
        50% {
            background-position: 100% 50%;
        }
        /* Al final de la animación, el fondo vuelve a la posición inicial */
        100% {
            background-position: 0% 50%;
        }
    }

    /* La clase 'proyecto es el contenedor individual de cada proyecto' */
    .proyecto {
        /* Utiliza flexbosx para organizar los elementos en columna */
        display: flex;
        /* Establece la dirección de los elementos en columna */
        flex-direction: column;
        /* Aplica un borde de 2px sólido y color gris claro (#ddd) alrededor del proyecto */
        border: 2px solid #000000;
        /* Aplica un borde redondeado de 8px a las esquinas del contenedor del proyecto */
        border-radius: 8px;
        /* Oculta cualquier contenido que se desborde del contenedor */
        overflow: hidden;    
        /* Establece un color de fondo claro para el proyecto */
        background-color: #5badd6;
        /* Define el ancho máximo del proyecto en 222px */
        max-width: 222px;
        /* Hace que el contenedor se ajuste flexiblemente ocupando al menos 300px de ancho */
        flex: 1 1 300px;
        /* Asegura un espaciado consistente entre elementos hijos */
        gap: 12px;     
    }

    /* Estilo para las imágenes dentro del contenedor 'proyecto' */
    .proyecto img {
        /* Agrega un padding de 15px alrededor de la información */
        padding: 15px;
        /* Centra el texto dentro del contenedor */
        text-align: center;
    }

    /* Estilo pra los títulos de los proyectos */
    .proyecto-info h3 {
        /* Establece un margen superior e inferior de 10px */
        margin: 10px 0;
        /* Define el tamaño de la fuente a 1.3rem (relativo al tamaño de fuente del contenedor) */
        font-size: 1.3em;
        text-align: center;
        /* Aplica un color gris oscuro (#333) al texto */
        color: #333;
    }

    /* Estilo para los párrafos de los proyectos */
    .proyecto-info p {
        /* Establece un margen superior e inferior de 10px */
        margin: 10px 0;
        /* Define el tamaño de la fuente a 1em (igual al tamaño de fuente base) */
        font-size: 1em;
        /* Aplica un color gris más oscuro para mejor legibilidad */
        color: #3a3a3a;
        /* Asegura que el texto esté centrado */
        text-align: center;
    }

    /* La clase 'proyecto-links' organiza los enlaces y botones del proyecto */
    .proyecto-links {
        /* Utiliza flexbox para organizar los enlaces en una columna */
        display: flex;
        /* Establece la dirección de los elementos en columna */
        flex-direction: column;
        /* Establece un espacio de 10px entre los elementos */
        gap: 10px;
        /* Agrega un margen superior de 10px */
        margin-top: 10px;
    }

    /* Estilo para el botón 'Ver Más' dentro de la clase 'proyecto-links' */
    .proyecto-links .btn-ver-mas {
        /* Aplica un color de fondo azul (#007BFF) al botón */
        background-color: #007BFF;
        /* Establece el color del texto en blanco */
        color: #fff;
        /* Agrega un padding de 10px en vertical y 15px en horizontal */
        padding: 10px 15px;
        /* Redondea las esquinas del botón */
        border-radius: 5px;
        /* Elimina el subrayado del texto del enlace */
        text-decoration: none;
        text-align: center;
        /* Aplica una transición suave al cambiar el color de fondo */
        transition: background-color 0.3s;
    }

    /* Estilo para cuando el botón "Ver Más" es hover */
    .proyecto-links .btn-ver-mas:hover {
        /* Cambia el color de fondo a un azul más oscuro (#0056b3) al pasar el cursor */
        background-color: #0056b3;
    }

    /* Estilo para el enlace a GitHub dentro de la clase 'proyecto-links' */
    .proyecto-links .github-link {
        /* Establece el color del texto en gris oscuro (#333) */
        color: #333;
        /* Elimina el subrayado del texto del enlace */
        text-decoration: none;
        text-align: center;
        padding-bottom: 10px;
        /* Aplica una transición suave al cambiar el color del texto */
        font-size: 0.9em;
    }

    /* Estilo para cuando el enlace a GitHub es hover */
    .proyecto-links .github-link:hover {
        /* Añade un subrayado al texto del enlace al pasar el cursor */
        text-decoration: underline;
    }
</style>
