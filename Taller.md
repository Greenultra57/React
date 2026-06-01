Parte 1: Investigación (Teoría)
1. ¿Qué es React?
React es una biblioteca de JavaScript utilizada para crear interfaces de usuario interactivas y dinámicas. Fue desarrollada por Meta Platforms y permite construir aplicaciones web mediante componentes reutilizables. React facilita la actualización de la interfaz cuando cambian los datos, mejorando el rendimiento y la experiencia del usuario.

2. ¿Por qué usar React?
React es una de las herramientas más utilizadas en el desarrollo web moderno debido a sus ventajas:

Permite crear interfaces de usuario rápidas y dinámicas.
Utiliza componentes reutilizables, lo que reduce la duplicación de código.
Emplea el Virtual DOM para optimizar el rendimiento de las aplicaciones.
Facilita el mantenimiento y la escalabilidad de los proyectos.
Cuenta con una gran comunidad y abundante documentación.
Es ampliamente utilizado por empresas, lo que aumenta las oportunidades laborales para los desarrolladores.

3. ¿Qué necesito saber antes?

HTML

Estructura de una página web.
Etiquetas, formularios y enlaces.

CSS

Estilos básicos.
Diseño responsivo.
Flexbox y Grid.

JavaScript

Variables y tipos de datos.
Funciones.
Objetos y arreglos.
Condicionales y bucles.
Conceptos modernos de ES6+ como arrow functions, destructuring, módulos y promesas.

Herramientas de desarrollo

Uso básico de la terminal.
Manejo de npm (Node Package Manager).
Conceptos básicos de Git y control de versiones.

Parte 2: Ya se hizo

Parte 3: 
1. ![Cambios al reemplazar en App.js](image.png)
2. ![Cambios al usar Saludo.js y App.js](image-1.png)

Parte 4:

¿Qué es JSX?

JSX (JavaScript XML) es una sintaxis que permite escribir estructuras parecidas a HTML dentro de JavaScript. React utiliza JSX para describir cómo debe verse la interfaz y luego lo transforma internamente en llamadas de JavaScript.

const titulo = <h1>Hola React</h1>;

¿Qué es un componente funcional?

Un componente funcional es una función de JavaScript que devuelve JSX. React ejecuta esa función para mostrar una parte de la interfaz.

function Saludo() {
  return <h1>Bienvenido</h1>;
}

¿Qué son los props en React?

Los props (properties) son datos que un componente padre envía a un componente hijo.

Sirven para personalizar componentes reutilizables.

function Saludo(props) {
  return <h1>Hola {props.nombre}</h1>;
}


¿Cómo se actualiza la pantalla automáticamente al cambiar datos?

React utiliza un sistema llamado re-renderizado.

Cuando cambian:

Los props
El state

React vuelve a ejecutar el componente y actualiza automáticamente la interfaz.

import { useState } from "react";

function Contador() {
  const [contador, setContador] = useState(0);

  return (
    <div>
      <p>Valor: {contador}</p>

      <button onClick={() => setContador(contador + 1)}>
        Incrementar
      </button>
    </div>
  );
}

¿Qué hace el useState?

useState es un Hook que permite guardar datos dentro de un componente funcional y actualizarlos cuando sea necesario.

const [estado, setEstado] = useState(valorInicial);


Entregables / Evaluación

¿Pudiste correr npm start?
Si lo logré, me salio la página

¿Modificaste el App.js?
Lo que pedía en los puntos, agregando el Saludo.js

¿Creaste tu primer componente?
Más o menos, simplemente copie y pegué tal cual lo del taller

¿Implementaste props? - Investiga que son los props
Los props son los objetos que permiten pasar datos y funciones entre componentes, específicamente desde un componente "padre" hacia un componente "hijo". Respondiendo lo primero, también más o menos, solo copie y pegue lo del taller

¿Hiciste el mini-proyecto del contador? - No te preocupes, solo era intentarlo.
Si, logré hacer el contador

¿Investigaste los 5 puntos clave?
Solo el cuarto, realmente no sabia que era un prop.