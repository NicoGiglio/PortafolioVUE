<script setup>
import linkedin from '/src/assets/linkedin_icon.svg';
import instagram from '/src/assets/instagram_icon.svg';
import github from '/src/assets/github_icon.svg';
import cvitae from '/src/assets/curriculum.svg';

const title = 'Nicolas Giglio';
const descripcion = 'QA Analyst';
const residencia = 'San Rafael, Mendoza, Argentina';
const presentacion = [
    'Hola, bienvenido a mi portafolio personal.', 
    'Mi nombre es Nicolás y soy un QA Analyst especializado en Manual Testing para aplicaciones Web y Mobile.'
];
const redesSociales = [
    { id: 1, name: 'Linkedin', src: linkedin, url: 'https://www.linkedin.com/in/santiagonicolasgiglio'},
    { id: 2, name: 'Instagram', src: instagram, url: 'https://www.instagram.com/nicogiglio.1'},
    { id: 3, name: 'GitHub', src: github, url:'https://www.github.com/NicoGiglio'},
    { id: 4, name: 'Curriculum', src: cvitae, url:''}
];
const telefono = '+54 9 2634-589061';
</script>

<template>
    <section class="datos-personales">
        <div class="card">
            <h1>{{title}}</h1>
            <h2>{{descripcion}}</h2>
            <p v-for="(line, index) in presentacion" :key="index">
            {{ line }}
            </p>
            <ul class="container-lista">
                <li v-for="red in redesSociales" :key="red.id">
                    <a :href="red.url"><img class="icon-redsocial" :src="red.src" width="35rem" :alt="red.name"></a>
                </li>
            </ul>
            <h3>Tel:{{ telefono }}</h3>
            <h4>{{residencia}}</h4>
        </div>        
    </section>
</template>

<style scoped>
h1 {
    font-size: 2.5rem;
}

p {
    font-size: 1.2rem;
    font-weight: 600;
    margin-bottom: 1rem;
}

.card {
    background-color: rgb(28, 41, 52);
    border-radius: 10px;
    padding: 10px;
    margin: 10px;
    text-align: center;
}

.container-lista {
    display: flex;
    justify-content: center;
    list-style-type: none;
    padding: 0;
}

.icon-redsocial {
    align-items: center;
    background-color: aliceblue;
    border-radius: 50%;
    padding: 2px;
    margin: 5px;
    box-shadow: 0 0 5px rgba(95, 125, 205, 0.934);    
}

.icon-redosocial:hover {
    background-color: rgb(28, 41, 52);
    box-shadow: 0 0 5px rgba(251, 249, 205, 0.934);
}

h3 {
    font-size: 1.2rem;
    font-weight: 600;
}

</style>