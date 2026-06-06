¡Bienvenido a la **Fase 2**! Hasta ahora, en la Fase 1, aprendiste a crear componentes estáticos (vistas que no cambian). Pero una aplicación web necesita vida: botones que hacen cosas, datos que se actualizan, llamadas a servidores.

En tus días de jQuery, dabas vida a la página buscando elementos y adjuntándoles eventos (`$.on()`), mutando el DOM o usando `$(document).ready()`. En React, toda esta interactividad se maneja con **Hooks**.

**¿Qué es un Hook?** Son funciones especiales nativas de React (todas empiezan con la palabra `use`, como `useState`, `useEffect`) que te permiten "engancharte" a las características de React, como guardar datos o escuchar eventos del ciclo de vida del componente.

Prepárate, porque aquí es donde la magia declarativa de React brilla de verdad.

---

### Paso 1: Manejo de Eventos (Adiós a `$('#btn').on('click')`)

En jQuery, la vista (HTML) y la lógica (JS) estaban separadas, por lo que tenías que "conectar" los eventos manualmente. En React, al usar JSX, conectas el evento **directamente en la etiqueta**.

**La Analogía con jQuery:**
En vez de buscar el id y asignarle un evento, le pasas una función directamente al atributo del evento. Nota que en React los eventos se escriben en *camelCase* (`onClick`, `onSubmit`, `onChange` en lugar de `onclick`).

```jsx
// src/App.jsx
export default function App() {
  // Creamos la función que manejará el evento
  const saludar = () => {
    alert("¡Hola! Acabas de hacer clic.");
  };

  return (
    <div style={{ padding: '20px' }}>
      <h1>Eventos en React</h1>
      {/* Pasamos la función al evento onClick (¡SIN paréntesis al final!) */}
      <button onClick={saludar}>Haz clic aquí</button>
    </div>
  );
}

```

*Regla de Jr: Pasas la función `saludar`, no el resultado `saludar()`. Si pones paréntesis, la función se ejecutará sola al cargar la página.*

---

### Paso 2: El Estado con `useState` (La memoria de tu componente)

En jQuery, si querías un contador, leías el número del DOM (`$('#numero').text()`), le sumabas 1 en JavaScript, y luego volvías a escribir en el DOM (`$('#numero').text(nuevoValor)`). El DOM era tu base de datos.

En React, el DOM NUNCA guarda la información. La información vive en una variable especial llamada **Estado (State)**.

Cuando usas el hook `useState`, React te devuelve dos cosas:

1. Una variable con el valor actual.
2. Una función para actualizar ese valor.

**La regla de oro:** ¡Cuando llamas a la función actualizadora, React vuelve a dibujar (re-renderiza) el componente automáticamente para mostrar el nuevo dato!

```jsx
// 1. IMPORTANTE: Siempre debes importar el Hook desde 'react'
import { useState } from 'react';

export default function App() {
  // 2. Inicializamos el estado.
  // "contador" es la variable (empieza en 0).
  // "setContador" es la función que usaremos para cambiarlo.
  const [contador, setContador] = useState(0); 

  return (
    <div style={{ padding: '20px' }}>
      <h1>Contador: {contador}</h1>
      
      {/* Al hacer clic, le decimos a setContador que guarde el nuevo valor */}
      <button onClick={() => setContador(contador + 1)}>
        Sumar +1
      </button>
      
      <button onClick={() => setContador(0)} style={{ marginLeft: '10px' }}>
        Reiniciar
      </button>
    </div>
  );
}

```

*¡Pruébalo! Nota cómo no tuvimos que decirle al `<h1>` que se actualice. Cambiamos el estado y React se encargó de actualizar el HTML. ¡Ese es el poder declarativo!*

---

### Paso 3: Inputs y Formularios (Componentes Controlados)

En jQuery, dejabas que el usuario escribiera en un `<input>`, y cuando hacía clic en "Enviar", usabas `$('#miInput').val()` para atrapar el texto.

En React, preferimos saber qué está escribiendo el usuario *tecla por tecla*. A esto se le llama **Componente Controlado**, donde el `useState` es la única fuente de la verdad.

```jsx
import { useState } from 'react';

export default function Formulario() {
  // Estado para guardar lo que el usuario escribe
  const [texto, setTexto] = useState("");

  const manejarEnvio = (evento) => {
    evento.preventDefault(); // Evitamos que la página se recargue (igual que en jQuery)
    alert(`Enviando a la base de datos: ${texto}`);
    setTexto(""); // Limpiamos el input después de enviar
  };

  return (
    <form onSubmit={manejarEnvio} style={{ padding: '20px' }}>
      <h2>Escribe algo mágico:</h2>
      <input 
        type="text" 
        value={texto} // El input siempre muestra lo que hay en el estado
        onChange={(e) => setTexto(e.target.value)} // Cada vez que teclea, actualizamos el estado
        placeholder="Ej. React es genial"
      />
      <button type="submit">Enviar</button>

      {/* Como bono, podemos mostrar el texto en vivo: */}
      <p>Vista previa en vivo: <strong>{texto}</strong></p>
    </form>
  );
}

```

---

### Paso 4: Efectos Secundarios con `useEffect` (Tu nuevo `$(document).ready()`)

Aquí es donde muchos Jrs. se confunden, así que vamos con calma. Un componente de React debe ser puro: recibe datos y devuelve UI. Pero a veces necesitas hacer cosas que salen de ese flujo, como:

* Hacer una petición al servidor (`$.ajax` o `fetch`).
* Configurar un temporizador (`setInterval`).
* Manipular algo fuera de React.

Todo eso son "Efectos Secundarios" y viven dentro del hook `useEffect`.

**La anatomía de `useEffect(funcion, [dependencias])`:**
El arreglo de dependencias (el segundo parámetro) controla CUÁNDO se ejecuta el efecto.

* `useEffect(fn)` (Sin arreglo): Se ejecuta después de **CADA** renderizado. (Peligroso, casi no se usa).
* `useEffect(fn, [])` (Arreglo vacío): Se ejecuta **SOLO UNA VEZ** cuando el componente aparece por primera vez. **¡Este es tu equivalente exacto a `$(document).ready()`!**
* `useEffect(fn, [variable])`: Se ejecuta la primera vez y **cada vez que esa `variable` cambie**.

**Ejemplo real: Petición a una API (Fetch)**

```jsx
import { useState, useEffect } from 'react';

export default function ListaUsuarios() {
  const [usuarios, setUsuarios] = useState([]);
  const [cargando, setCargando] = useState(true); // Estado de carga

  // useEffect con arreglo vacío [] = Ejecutar solo al montar (cargar) el componente
  useEffect(() => {
    // Simulamos una llamada a una API
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(respuesta => respuesta.json())
      .then(datos => {
        setUsuarios(datos);   // Guardamos los datos en el estado
        setCargando(false);   // Quitamos el mensaje de "cargando"
      });
  }, []); // <--- ¡No olvides este arreglo vacío o harás un bucle infinito!

  return (
    <div style={{ padding: '20px' }}>
      <h2>Directorio de Usuarios</h2>
      {/* Si cargando es true, mostramos un mensaje, sino la lista */}
      {cargando ? (
        <p>Cargando datos desde el servidor...</p>
      ) : (
        <ul>
          {usuarios.map(usuario => (
            <li key={usuario.id}>{usuario.name} - {usuario.email}</li>
          ))}
        </ul>
      )}
    </div>
  );
}

```

---

### Paso 5: Tocando el DOM real con `useRef` (La puerta de escape)

A lo largo de este curso te he dicho: *"Nunca manipules el DOM real, React lo hace por ti"*. Y es cierto en el 95% de los casos.

Pero, ¿qué pasa si necesitas hacer `.focus()` en un input cuando se abre un modal? ¿O si necesitas medir cuántos píxeles de alto tiene un `<div>`? ¿O si quieres integrar un mapa interactivo viejo de jQuery dentro de tu aplicación moderna?

Para esos casos raros donde *necesitas* tocar un elemento del DOM real, React nos da el hook `useRef`.

**La Analogía:** `useRef` es la forma en la que React te permite usar el equivalente a `document.getElementById()`, pero sin romper la matriz del Virtual DOM.

```jsx
import { useRef } from 'react';

export default function EnfoqueInput() {
  // 1. Creamos la referencia (empieza vacía)
  const inputReferencia = useRef(null);

  const hacerFoco = () => {
    // 3. inputReferencia.current contiene exactamente el nodo DOM nativo
    // ¡Es como si hubiéramos hecho document.getElementById('miInput')!
    inputReferencia.current.focus();
    inputReferencia.current.style.backgroundColor = 'yellow'; // Manipulación nativa
  };

  return (
    <div style={{ padding: '20px' }}>
      {/* 2. Le pegamos la referencia al elemento HTML usando la prop "ref" */}
      <input 
        ref={inputReferencia} 
        type="text" 
        placeholder="Mírame cuando hagas clic..." 
      />
      <button onClick={hacerFoco} style={{ marginLeft: '10px' }}>
        Hacer Focus
      </button>
    </div>
  );
}

```
Decirle a un Jr. que viene de jQuery "simplemente únelos" es como darle tres motores diferentes y decirle "ahora arma un coche".

En jQuery, "unir" funcionalidades distintas en una misma página significaba tener cuidado de que tus variables no chocaran, que tus selectores `$('.btn')` no activaran el botón equivocado, y tener un `scripts.js` de 1000 líneas.

En React, a esto se le llama **Composición de Componentes**. Es el arte de tomar pequeños bloques de LEGO independientes y ensamblarlos en una placa base para formar algo más grande.

Vamos a ver exactamente **cómo se unen** estos tres componentes en tu proyecto Vite. Te enseñaré la forma profesional de hacerlo: separándolos en archivos para mantener tu código limpio.

---

### Paso 1: Organizar tus piezas de LEGO (Crear carpetas)

Nunca escribimos todo en `App.jsx`. Vamos a crear una carpeta para guardar nuestras piezas.
Dentro de tu proyecto, ve a la carpeta `src/` y crea una nueva carpeta llamada `components/`.

Tu estructura se verá así:

```text
src/
 ├── components/       <-- ¡Nueva carpeta!
 │    ├── Contador.jsx
 │    ├── Formulario.jsx
 │    └── ListaUsuarios.jsx
 ├── App.jsx
 └── main.jsx

```

---

### Paso 2: Crear las piezas independientes

Vamos a crear los 3 archivos dentro de la carpeta `src/components/`. Nota cómo cada archivo tiene la palabra mágica **`export default`** al principio. Esto le dice a Vite: *"Permite que este componente pueda ser usado en otros archivos"*.

**1. Archivo: `src/components/Contador.jsx**`

```jsx
import { useState } from 'react';

export default function Contador() {
  const [contador, setContador] = useState(0); 

  return (
    <div style={{ border: '1px solid #ccc', padding: '15px', marginBottom: '15px' }}>
      <h2>1. El Contador</h2>
      <p>Valor actual: {contador}</p>
      <button onClick={() => setContador(contador + 1)}>Sumar +1</button>
    </div>
  );
}

```

**2. Archivo: `src/components/Formulario.jsx**`

```jsx
import { useState } from 'react';

export default function Formulario() {
  const [texto, setTexto] = useState("");

  const manejarEnvio = (e) => {
    e.preventDefault();
    alert(`Enviado: ${texto}`);
    setTexto(""); 
  };

  return (
    <div style={{ border: '1px solid #ccc', padding: '15px', marginBottom: '15px' }}>
      <h2>2. El Formulario</h2>
      <form onSubmit={manejarEnvio}>
        <input 
          type="text" 
          value={texto} 
          onChange={(e) => setTexto(e.target.value)} 
          placeholder="Escribe algo..."
        />
        <button type="submit" style={{ marginLeft: '10px' }}>Enviar</button>
      </form>
      <p>Escribiendo: {texto}</p>
    </div>
  );
}

```

**3. Archivo: `src/components/ListaUsuarios.jsx**`

```jsx
import { useState, useEffect } from 'react';

export default function ListaUsuarios() {
  const [usuarios, setUsuarios] = useState([]);
  const [cargando, setCargando] = useState(true);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(respuesta => respuesta.json())
      .then(datos => {
        // Solo tomamos los primeros 3 para no hacer la lista enorme
        setUsuarios(datos.slice(0, 3)); 
        setCargando(false);
      });
  }, []);

  return (
    <div style={{ border: '1px solid #ccc', padding: '15px' }}>
      <h2>3. Lista de la API</h2>
      {cargando ? (
        <p>Cargando datos...</p>
      ) : (
        <ul>
          {usuarios.map(usuario => (
            <li key={usuario.id}>{usuario.name}</li>
          ))}
        </ul>
      )}
    </div>
  );
}

```

---

### Paso 3: El Ensamblaje Final en `App.jsx`

Aquí es donde ocurre la magia. Vamos a ir a nuestro archivo `src/App.jsx`.
Para usar nuestros componentes, necesitamos **importarlos** (traerlos de sus archivos) y luego **renderizarlos** (escribirlos como si fueran etiquetas HTML).

Borra todo lo que tengas en `App.jsx` y pon esto:

```jsx
// 1. IMPORTAMOS LAS PIEZAS DE LEGO
// El editor (si instalaste las extensiones) a veces hace esto por ti automáticamente al escribir <Contador>
import Contador from './components/Contador';
import Formulario from './components/Formulario';
import ListaUsuarios from './components/ListaUsuarios';

export default function App() {
  return (
    // En React, debes devolver un solo "contenedor padre". 
    // Usamos un div principal para envolver todo.
    <div style={{ fontFamily: 'sans-serif', maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      
      <h1 style={{ textAlign: 'center' }}>Mi Dashboard en React</h1>
      <p style={{ textAlign: 'center', color: 'gray' }}>Ensamblando piezas independientes</p>

      {/* 2. ENSAMBLAMOS LAS PIEZAS */}
      {/* ¡Mira qué limpio queda el código principal! Ocultamos toda la lógica compleja dentro de cada archivo */}
      
      <Contador />
      
      <Formulario />
      
      <ListaUsuarios />

    </div>
  );
}

```

### El gran momento "¡Ajá!" para el desarrollador de jQuery:

Si guardas todos los archivos y miras tu navegador, verás los tres bloques funcionando perfectamente. Pero fíjate en lo más importante:

* **Aislamiento Total:** Si haces clic 50 veces en el botón del `Contador`, el componente `ListaUsuarios` no se entera, no se vuelve a dibujar y no vuelve a llamar a la API.
* **Cero colisiones:** En jQuery, si tuvieras dos formularios en la misma página, tendrías que asegurarte de que sus inputs tuvieran IDs diferentes (`#input1`, `#input2`). En React, la variable `texto` que vive en el `Formulario` está "encerrada" en su propio mundo. Podrías poner 5 `<Formulario />` en `App.jsx` y **cada uno funcionaría de forma independiente sin mezclar sus textos**.

A esto nos referimos con la "Componentización". Tu `App.jsx` ya no es un espagueti de lógica; es simplemente el lugar donde decides en qué orden aparecen las cosas en la pantalla.


---

### Resumen de la Fase 2 🚀

Has dominado las 4 herramientas principales para darle vida a React 19:

1. **Eventos en línea:** Usas `onClick`, `onChange` y les pasas funciones.
2. **`useState`:** Para guardar datos que, cuando cambian, actualizan la pantalla mágicamente.
3. **`useEffect`:** Para conectarte con el mundo exterior (APIs, timers) en el momento exacto (como en tu antiguo document.ready).
4. **`useRef`:** Tu botón de emergencia para cuando de verdad necesitas tocar un elemento HTML directamente.

Con tu stack (Vite + pnpm + React 19) y estos 4 ganchos (Hooks), **ya tienes el conocimiento necesario para construir el 80% de cualquier aplicación frontend moderna del mundo real.**

Juega uniendo el contador, el formulario y la lista de la API en tu `App.jsx`. Cuando lo hayas asimilado, dímelo y pasaremos a la **Fase 3: Single Page Applications y Enrutamiento (React Router)**, donde aprenderás a crear una web con múltiples "páginas" sin que el navegador recargue jamás.