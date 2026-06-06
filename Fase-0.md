# Fase 0: El Cambio de Paradigma (Desaprendiendo jQuery)

Bienvenido al mundo de React. Tu misión en esta etapa no es escribir código perfecto, sino entender **cómo piensa React**. Vamos a explorar los tres pilares de esta nueva mentalidad.

## 1. Imperativo vs. Declarativo (El corazón de React)

Esta es la mayor diferencia entre jQuery y React.

* **jQuery es Imperativo (El "Cómo"):** Tú le das al navegador instrucciones paso a paso de *cómo* hacer las cosas. Eres como un chef micro-gestor dictando cada movimiento.
* **React es Declarativo (El "Qué"):** Tú le dices a React *qué* quieres ver en la pantalla según los datos que tienes, y React se encarga de averiguar cómo actualizar el navegador. Eres como un cliente en un restaurante: solo pides "una hamburguesa" y confías en que la cocina (React) sabe cómo hacerla.

**Veámoslo con un ejemplo: Un botón que oculta y muestra un texto.**

**El estilo jQuery (Imperativo):**
Tienes que buscar los elementos en el DOM, escuchar el evento, y mutar (cambiar) el DOM directamente.

```javascript
// jQuery: Tienes que decirle paso a paso qué hacer
$('#miBoton').on('click', function() {
    if ($('#miTexto').is(':visible')) {
        $('#miTexto').hide();
        $(this).text('Mostrar Texto');
    } else {
        $('#miTexto').show();
        $(this).text('Ocultar Texto');
    }
});

```

**El estilo React (Declarativo):**
En React, no buscas elementos con `$()`. En su lugar, tienes una "variable" especial llamada **Estado (State)**. Tu interfaz gráfica es simplemente un reflejo de ese estado.

```javascript
// React: Describes cómo se ve la UI dependiendo de una variable (estado)
let mostrarTexto = false; // Este es nuestro "estado"

// Si mostrarTexto es verdadero, la UI se ve de una forma. Si es falso, de otra.
<button>
  {mostrarTexto ? 'Ocultar Texto' : 'Mostrar Texto'}
</button>

{mostrarTexto ? <p>¡Hola, aquí estoy!</p> : null}

```

**Conclusión para el Jr:** Deja de pensar en "buscar un elemento y cambiarle la clase o el texto". Empieza a pensar: *"¿Qué datos determinan lo que el usuario ve? Si esos datos cambian, ¿cómo debería verse la pantalla?"*

---

## 2. El Virtual DOM (Por qué React es tan rápido)

En tu experiencia con JavaScript y HTML, sabes que el DOM (Document Object Model) es la estructura de árbol que representa tu página web.

**El problema:** Manipular el DOM real (lo que hace jQuery con `.append()`, `.remove()`, `.css()`) es la operación más lenta que puede hacer un navegador. Si tienes una tabla con 1000 filas y cambias un solo dato, actualizar todo el DOM es lentísimo.

**La solución de React: El Virtual DOM.**
React es muy inteligente. En lugar de tocar el DOM real directamente, crea una copia en memoria de todo tu HTML. Esta copia es súper ligera y se llama Virtual DOM.

**¿Cómo funciona la magia?**

1. Ocurre un cambio en tu aplicación (ej. el usuario hace clic en un botón).
2. React no va corriendo a cambiar el navegador. Primero, crea un **nuevo** Virtual DOM con los cambios.
3. React compara el nuevo Virtual DOM con el Virtual DOM anterior. A este proceso se le llama **"Diffing"** (encontrar las diferencias).
4. React descubre: *"Ah, entre toda esta página gigante, lo único que cambió fue el texto de este pequeño párrafo"*.
5. React va al navegador (al DOM real) y actualiza **SOLAMENTE** ese pequeño párrafo. A esto se le llama **"Reconciliación"**.

**Conclusión para el Jr:** Nunca más vas a interactuar con el DOM real directamente. Olvídate de `document.getElementById` o de `document.createElement`. Tú trabajas con el Virtual DOM (escribiendo componentes en React), y React hace el trabajo sucio y pesado en el DOM real por ti de la forma más optimizada posible.

---

## 3. Pensar en Componentes (Component-Based Architecture)

Históricamente, hacíamos páginas web separando las cosas por "tecnologías": un archivo `index.html` gigante para la estructura, un `style.css` gigante para los estilos, y un `main.js` gigante para la lógica.

React destruye esta idea y nos propone separar la aplicación por **funcionalidades o bloques de UI** llamados **Componentes**.

Imagina que tu página web es un castillo de LEGO. Un componente es una sola pieza de LEGO.

Si miras una página como YouTube, no es "una gran página web". Es un conjunto de componentes ensamblados:

* Un `<BarraDeNavegacion />` en la parte superior.
* Un `<MenuLateral />` a la izquierda.
* Una `<ListaDeVideos />` en el centro.
* Que por dentro tiene muchos componentes `<TarjetaDeVideo />`.



**¿Cuáles son las súper ventajas de esto?**

1. **Reutilización:** Si creas un componente `<BotonRojo />`, puedes usarlo 50 veces en tu página sin copiar y pegar HTML. Si un día el jefe quiere que el botón sea azul, solo cambias el código de ESE componente, y los 50 botones se actualizan automáticamente en toda la web.
2. **Aislamiento:** Si hay un bug (error) en el `<MenuLateral />`, no va a romper la `<ListaDeVideos />`. Cada pieza funciona de manera independiente con su propia lógica (su propio JavaScript) y su propia estructura (su propio HTML).

**Conclusión para el Jr:** Antes de escribir una sola línea de código, cuando veas un diseño que tienes que programar, entrecierra los ojos y divídelo en cajas (componentes). Cada caja será una función de JavaScript independiente.

---

### Tu tarea mental antes de pasar a la Fase 1:

La próxima vez que entres a Twitter, Netflix o cualquier sitio moderno, no veas "una página". Intenta identificar cuáles son los componentes. Identifica qué partes de la pantalla cambian cuando haces clic (eso es el estado).

Si logras entender que **UI = Función(Estado)** (La interfaz es simplemente el resultado visual de tus datos en un momento dado), ¡ya tienes la mitad del camino dominado para ser un experto en React!