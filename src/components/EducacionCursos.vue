<script setup>
  import { ref } from 'vue';
  const fechaColor = ref([]);
  fechaColor.value = [
    {color: "#41516C"},
    {color: "#41516C"},
    {color: "#41516C"},
    {color: "#41516C"},
  ];
  const educacion = ref([]);
  educacion.value = [
    {fecha: "2006-2011", titulo: "Licenciado en Enología", descripcion: "Licenciatura en Enología, completa, realizada en la Universidad Juan Agustín Maza.", enlace: "https://www.umaza.edu.ar/enologia"},
    {fecha: "2016", titulo: "Diplomatura en Desarrollo Sostenible", descripcion: "Diplomatura finalizada en Desarrollo Sostenible dictada por la UTN-BA.", enlace: "https://www.linkedin.com/in/santiagonicolasgiglio/details/education/1707061882049/single-media-viewer/?profileId=ACoAAD5TThABYXN9DcNbzFgjvWTu8aIy3GUICOY"},
    {fecha: "2017-2018", titulo: "Máster en Sistemas Integrados de Gestión", descripcion: "Maestría completa en Sistemas Integrados de Gestión y RSE realizada en Centro Europeo de Posgrado y Empresa.", enlace: "https://www.linkedin.com/in/santiagonicolasgiglio/details/education/1635535908406/single-media-viewer/?profileId=ACoAAD5TThABYXN9DcNbzFgjvWTu8aIy3GUICOY"},
    {fecha: "2025-Presente", titulo: "Tecnicatura Universitario en Programación", descripcion: "Finalizando el primer año de la Tecnicatura en Programación en UTN-FRSR.", enlace: "https://www.frsr.utn.edu.ar/programacion/" },
  ];
</script>

<template>
<ul>
  <li v-for="(item, index) in educacion" :key="index" :style="{ '--fecha-color': fechaColor[index].color}">
  <div class="fecha">{{ item.fecha }}</div>
  <h3 class="title">{{ item.titulo }}</h3>
  <div class="descripcion">{{ item.descripcion }}</div>
  <!--Aqui vemos el uso de v-bind (:) que bindeamos el atrubuto href del html con el item.enlace-->
  <a class="enlace" :href="item.enlace" target="_blank">Saber más</a>  
  </li>
</ul>
</template>

<style scoped>
/* Estilos generales */
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap");
/* Reseteo de estilos básicos para todos los elementos y pseudo-elementos */
*,
*::before,
*::after {
  margin: 0; /* Elimina el margen predeterminado */
  padding: 0; /* Elimina el padding predeterminado */
  box-sizing: border-box; /* Incluye el padding y el borde en el tamaño total del elemento */
}

/* Estilos para el cuerpo de la página */
body {
  --color: rgba(30, 30, 30); /* Color de texto principal */
  --bgColor: rgba(245, 245, 245); /* Color de fondo principal */
  min-height: 100vh; /* Altura mínima del cuerpo para cubrir toda la ventana */
  display: grid; /* Utiliza el moedlo de caja de cuadrícula */
  align-content: center; /* Centra el contenido verticalmente */
  gap: 2rem; /* Espacio entre filas y columnas */
  padding: 2rem; /* Espacio interno alrededor del contenido */
  font-family: "Poppins", sans-serif; /* Fuente principal */
  color: var(--color); /* Aplica el color de texto definido en la variable */
  background: var(--bgColor); /* Aplica el color de fondo definido en la variable */
}

/* Estilo para la lista */
ul {
  --col-gap: 2rem; /* Espacio entre columnas */
  --row-gap: 2rem; /* Espacio entre filas */
  --line-w: 0.25rem; /* Ancho de la línea vertical, que conecta los elementos de la lísta */
  display: grid; /* Utiliza el modelo de caja de cuadrícula */
  grid-template-columns: var(--line-w) 1fr; /* Define dos columnas: una para la línea y otra para el contenido */
  grid-auto-columns: max-content; /* Define el tamaño automático de las columnas */
  column-gap: var(--col-gap); /* Espacio entre columnas */
  list-style: none; /* Elimina los puntos de la lista */
  width: min(60rem, 90%); /* Ancho máximo de la lista entre 60rem y el 90% del ancho de la ventana */
  margin-inline: auto; /* Centra la lista horizontalmente */
}


/* Estilo para la linea vertical que conecta los elementos de la lista */
ul::before {
  content: ""; /* Ellemento vacío para crear la línea */
  grid-column: 1; /* Coloca  la línea en la primera columna de la cuadrícula */
  grid-row: 1 / span 20; /* La línea se extiende sobre varias filas (20) */
  background: rgb(225, 225, 225); /* Color de fondo de la línea */
  border-radius: calc(var(--line-w) / 2); /* Bordes redondeados para la línea */
}

/* EStilo para los elementos de la lista que no son el último */
ul li:not(:last-child) { /* Aplica margen inferior a todos los elementos de la lista excepto al último */
  margin-bottom: var(--row-gap); /* Espacio entre filas */
}

/* Estilo para cada ítem de la lista */
ul li {
  grid-column: 2; /* Coloca cada ítem en la segunda columna de la cuadrícula */
  --inlineP: 1.5rem; /* Espacio interno horizontal dentro de cada ítem */
  margin-inline: var(--inlineP); /* Margen horizontal alrededor de cada ítem */
  grid-row: span 2; /* Cada item ocupa dos filas de la cuadrícula */
  display: grid; /* Utiliza el modelo de caja de cuadrícula */
  grid-template-rows: min-content min-content min-content; /* Define tres filas de tamaño mínimo para el contenido */
}

/* Estilo para la fecha dentro de cada ítem */
ul li .fecha {
  --dateH: 3rem; /* Altura de la caja de la fecha */
  height: var(--dateH); /* Aplica la altura de la caja de la fecha */
  margin-inline: calc(var(--inlineP) * -1); /* Ajusta el margen horizontal para que la fecha sobresalga del ítem */
  text-align: center; /* Centra el texto dentro de la caja de la fecha */
  background-color: var(--fecha-color); /* Color de fondo de la caja de la fecha */
  color: white; /* Color del texto dentro de la caja de la fecha */
  font-size: 1.25rem; /* Tamaño de fuente del texto de la fecha */
  font-weight: 700; /* Grosor de fuente del texto de la fecha */
  display: grid; /* Utiliza el modelo de caja de cuadrícula */
  place-content: center;/* Centra el contenido tanto vertical como horizontalmente */
  position: relative; /* Posicionamiento relativo para los pseudo-elementos */
  border-radius: calc(var(--dateH) / 2) 0 0 calc(var(--dateH) / 2); /* Bordes redondeados en la parte izquierda */
}

/* Estilo para la parte inferior de la fecha, que parece un triángulo */
ul li .fecha::before {
  content: ""; /* Ellemento vacío para crear el triángulo */
  width: var(--inlineP); /* Ancho del triángulo */
  aspect-ratio: 1; /* Mantiene una proporción 1:1 de aspecto cuadrada */
  background: var(--accent-color); /* Color de fondo del triángulo */
  background-image: linear-gradient(rgba(0, 0, 0, 0.2) 100%, transparent); /* Degradado para dar efecto de sombra */
  position: absolute; /* Posicionamiento absoluto para colocar el triángulo */
  top: 100%; /* Coloca el triángulo justo debajo de la caja de la fecha */
  clip-path: polygon(0 0, 100% 0, 0 100%); /* Forma de triángulo */
  right: 0; /* Alinea el triángulo a la derecha de la caja de la fecha */
}

/* Estilo para el círculo que conecta la fecha con la línea */
ul li .fecha::after {
  content: ""; /* Ellemento vacío para crear el círculo */
  position: absolute; /* Posicionamiento absoluto para colocar el círculo */
  width: 2rem; /* Ancho del círculo */
  aspect-ratio: 1; /* Mantiene una proporción 1:1 de aspecto circular */
  background: var(--bgColor); /* Color de fondo del círculo */
  border: 0.3rem solid var(--accent-color); /* Borde del círculo */
  border-radius: 50%; /* Hace que el elemento sea circular */
  top: 50%; /* Centra el círculo verticalmente respecto a la caja de la fecha */
  transform: translate(50%, -50%); /* Ajusta la posición del círculo */
  right: calc(100% + var(--col-gap) + var(--line-w) / 2); /* Coloca el círculo a la derecha de la caja de la fecha */
}

/* EStilos para el títlo y la descripción dentro de cada ítem */
ul li .title,
ul li .descripcion {
  background: var(--bgColor); /* Color de fondo del título y la descripción */
  position: relative; /* Posicionamiento relativo para los pseudo-elementos */
  padding-inline: 1.5rem; /* Espacio interno horizontal */
}
ul li .title {
  overflow: hidden; /* Oculta cualquier contenido que desborde el contenedor */
  padding-block-start: 1.5rem; /* Espacio interno superior */
  padding-block-end: 1rem; /* Espacio interno inferior */
  font-weight: 500; /* Grosor de fuente del título */
}
ul li .descripcion {
  padding-block-end: 1.5rem; /* Espacio interno inferior */
  font-weight: 300; /* Grosor de fuente de la descripción */
}

/* Estilos para las sombras debajo del título y la descripción */
ul li .title::before,
ul li .descripcion::before { /* Pseudo-elementos para crear sombras debajo del título y la descripción */
  content: ""; /* Elemento vacío para crear la sombra */
  position: absolute; /* Posicionamiento absoluto para colocar la sombra */
  width: 90%; /* Ancho de la sombra */
  height: 0.5rem; /* Altura de la sombra */
  background: rgba(0, 0, 0, 0.5); /* Color de fondo de la sombra */
  left: 50%; /* Centra la sombra horizontalmente */
  border-radius: 50%; /* Bordes redondeados para la sombra */
  filter: blur(4px); /* Aplica un desenfoque para suavizar la sombra */
  transform: translate(-50%, 50%); /* Ajusta la posición de la sombra */
}
ul li .title::before {
  bottom: calc(100% + 0.125rem); /* Posiciona la sombra justo debajo del título */
}

ul li .descripcion::before {
  z-index: -1; /* Coloca la sombra detrás del contenido */
  bottom: 0.25rem; /* Posiciona la sombra justo debajo de la descripción */
}

/* Media query para pantallas más anchas (40rem o más) */
@media (min-width: 40rem) {
  ul {
    grid-template-columns: 1fr var(--line-w) 1fr; /* Define tres columnas: contenido, línea, contenido */
  }
  ul::before {
    grid-column: 2; /* Coloca la línea vertical en la segunda columna de la cuadrícula */
  }
  ul li:nth-child(odd) {
    grid-column: 1; /* Coloca los ítems impares en la primera columna */
  }
  ul li:nth-child(even) {
    grid-column: 3; /* Coloca los ítems pares en la tercera columna */
  }

  /* Ajusta para que el segundo item abarque dos filas */
  ul li:nth-child(2) {
    grid-row: 2/4; /* El segundo ítem abarca desde la fila 2 hasta la fila 4 */
  }

  /* Ajustes específicos para los ítems impares */
  ul li:nth-child(odd) .fecha::before {
    clip-path: polygon(0 0, 100% 0, 100% 100%); /* Cambia la forma del triángulo para los ítems impares (lo invierte) */
    left: 0; /* Alinea el triángulo a la izquierda de la caja de la fecha */
  }

  ul li:nth-child(odd) .fecha::after {
    transform: translate(-50%, -50%); /* Ajusta la posición del círculo para los ítems impares */
    left: calc(100% + var(--col-gap) + var(--line-w) / 2); /* Coloca el círculo a la izquierda de la caja de la fecha */
  }
  ul li:nth-child(odd) .fecha {
    border-radius: 0 calc(var(--dateH) / 2) calc(var(--dateH) / 2) 0; /* Bordes redondeados en la parte derecha para los ítems impares */
  }
}

/* Estilos para el enlace "Saber más" */
.credits {
  margin-top: 1rem; /* Margen superior */
  text-align: right; /* Alinea el texto a la derecha */
}
.credits a {
  color: var(--color); /* Color del enlace */
}
</style>