<script setup>
import HTML_CSS from '/src/components/icons/html-css.svg';
import js from '/src/components/icons/js.svg';
import java from '/src/components/icons/java.svg';
import python from '/src/components/icons/python.svg';
import sql from '/src/components/icons/sql.svg';
import cypress from '/src/components/icons/cypress.svg';
import playwright from '/src/components/icons/playwright.svg';
import selenium from '/src/components/icons/selenium.svg';
import git from '/src/components/icons/git.svg';
import vsc from '/src/components/icons/visual.svg';
import mysql from '/src/components/icons/mysql.svg';
import mongodb from '/src/components/icons/mongo.svg';
import arg from '/src/components/icons/arg.svg';
import eeuu from '/src/components/icons/eeuu.svg';
import { ref } from 'vue';

const habilidades = ref([
    {id:1, nombre:'Lenguajes de Programación', habilidades:[
            {id:1, categoria: 'Lenguajes de Programación', nombre: 'HTML/CSS', nivel: 'Intermedio', icono: HTML_CSS},
            {id:2, categoria: 'Lenguajes de Programación', nombre: 'JavaScript', nivel: 'Intermedio', icono: js},
            {id:3, categoria: 'Lenguajes de Programación', nombre: 'Java', nivel: 'Básico', icono: java},
            {id:4, categoria: 'Lenguajes de Programación', nombre: 'Python', nivel: 'Intermedio', icono: python},
            {id:5, categoria: 'Lenguajes de Programación', nombre: 'SQL', nivel: 'Intermedio', icono: sql},
        ]
    }, 
    {id:2, nombre:'Frameworks y Librerías', habilidades:[
            {id:1, nombre: 'Cypress', nivel: 'Intermedio', icono: cypress},
            {id:2, nombre: 'Playwright', nivel: 'Intermedio', icono: playwright},
            {id:3, nombre: 'Selenium', nivel: 'Básico', icono: selenium},
        ]
    },
    {id:3, nombre:'Herramientas de Software', habilidades:[
            {id:1, nombre: 'Git', nivel: 'Intermedio', icono: git},
            {id:2, nombre: 'VS Code', nivel: 'Intermedio', icono: vsc},
        ]
    },
    {id:4, nombre:'Bases de Datos', habilidades:[
            {id:1, nombre: 'MySQL', nivel: 'Intermedio', icono: mysql},
            {id:2, nombre: 'MongoDB', nivel: 'Básico', icono: mongodb},
        ]
    },
    {id:5, nombre:'Idiomas', habilidades:[
            {id:1, nombre: 'Español', nivel: 'Nativo', icono: arg},
            {id:2, nombre: 'Inglés', nivel: 'Avanzado', icono: eeuu},
        ]
    },
]);
</script>

<template>

    <!--Este componente vue funciona de esta forma:-->
    <div class="skills-contenedor">
        <!-- Se recorre el array de habilidades con v-for y se asigna la key habilidad.id -->
        <div v-for="habilidad in habilidades" :key="habilidad.id" class="skills-categoria">
            <!-- Se muestra el nombre de la habilidad -->
             <h3>{{ habilidad.nombre }}</h3>
             <ul class="skills">
                <!-- Se recorre el array habilidades y se asigna la key habilidad.id -->
                <li v-for="habilidad in habilidad.habilidades" :key="habilidad.id" class="skill">
                    <!-- Se muestra el ícono de la habilidad y el nombre de la habilidad con su nivel -->
                    <img :src="habilidad.icono" :alt="habilidad.nombre">
                    <!-- Se muestra el ícono de la hablidad y el  nombre de la habilidad con su nivel -->
                     <span>{{ habilidad.nombre }}: {{ habilidad.nivel }}</span>
                </li>
             </ul>
        </div>
    </div>
   <!--  <div class="skills-contenedor">        
        <div class="skills-categoria">
            <h3>Lenguajes de Programación</h3>
            <ul class ="skills">
                <li class="skill">
                    <img src="/src/components/icons/html-css.svg" alt="HTML/CSS" />
                    <span>HTML/CSS: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/js.svg" alt="JavaScript" />
                    <span>JavaScript: Intermedio</span>
                </li>
                 <li class="skill">
                    <img src="/src/components/icons/java.svg" alt="Java" />
                    <span>Java: Básico</span>
                </li>
                 <li class="skill">
                    <img src="/src/components/icons/python.svg" alt="Python" />
                    <span>Python: Intermedio</span>
                </li>
                 <li class="skill">
                    <img src="/src/components/icons/sql.svg" alt="SQL" />
                    <span>SQL: Intermedio</span>
                </li>
                
            </ul>
        </div>
        <div class="skills-categoria">
            <h3>Frameworks y Librerías</h3>
            <ul class ="skills">
                <li class="skill">
                    <img src="/src/components/icons/cypress.svg" alt="Cypress" />
                    <span>Cypress: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/playwright.svg" alt="Playwright" />
                    <span>Playwright: Intermedio</span>
                </li>
                 <li class="skill">
                    <img src="/src/components/icons/selenium.svg" alt="Selenium" />
                    <span>Selenium: Básico</span>
                </li>                
            </ul>
        </div>
        <div class="skills-categoria">
            <h3>Bases de Datos</h3>
            <ul class ="skills">
                <li class="skill">
                    <img src="/src/components/icons/mysql.svg" alt="MySQL" />
                    <span>MySQL: Intermedio</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/mongo.svg" alt="MongoDB" />
                    <span>MongoDB: Básico</span>
                </li>       
            </ul>
        </div>
        <div class="skills-categoria">
            <h3>Idiomas</h3>
            <ul class ="skills">
                <li class="skill">
                    <img src="/src/components/icons/arg.svg" alt="Español" />
                    <span>Español: Nativo</span>
                </li>
                <li class="skill">
                    <img src="/src/components/icons/eeuu.svg" alt="Inglés" />
                    <span>Inglés: Avanzado</span>
                </li>       
            </ul>
        </div>          
    </div>   -->
</template>

<style scoped>
.skills-contenedor {
    padding: 2rem;
    background-color: rgb(28, 41, 52);
}

.skills-categoria {
    margin-bottom: 20px;
}

.skills-categoria h3 {
    display: flex;
    justify-content: left;
    margin-bottom: 10px;
    font-size: 1.5em;
    color: aliceblue;
    font-size: 1.5em;
    font-weight: bold;;
}

.skills {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    justify-content: center; /* Se centran los items */
    padding: 0 10px; /* Se añade un poco de padding horizontal */
}

.skill {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 10px;
    background-color: rgba(241, 245, 243, 0.856);
    padding: 0.5em 1em; /* Más padding horizontal para mejor aspecto */
    border-radius: 8px;
    box-shadow: 0px 4px 12px rgba(2, 151, 151, 0.963);
    width: 220px; /* Ancho fijo en lugar de flex-grow */
    min-width: 200px; /* Ancho mínimo */
    max-width: 100%; /* Evita desbordamiento en móviles */
}

.skill:hover {
    background-color: rgba(2, 151, 151, 0.963);    
}

.skill img{
    width: 35px;
    height: 35px;
}

.skill span {
    font-size: 1em;
    color: #333;
}

.skill:hover {
    font-size: 1.1em;
    transition: 1s ease;
}

@media (max-width: 768px) {
    .skills-categoria h3{
        justify-content: center;;
    }

    .skill {
        justify-content: center;
    }
}
</style>