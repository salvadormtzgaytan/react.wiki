### Paso 1: Levantar tu Entorno de Trabajo (Tu nuevo Stack)

**La Analogía con el mundo clásico (jQuery/HTML):**
Antes, si querías usar una librería como jQuery o Bootstrap, ibas a su página, descargabas un archivo `.js` o copiabas una URL (CDN) y la pegabas en una etiqueta `<script>` en tu HTML. Si había un error en tu código, te enterabas hasta que abrías el navegador y revisabas la consola.

Hoy usamos un ecosistema más robusto. Déjame presentarte a tu nuevo equipo de trabajo:

* **Vite:** Es tu "servidor de desarrollo". Su trabajo es tomar todos tus archivos de React, traducirlos a JavaScript normal que el navegador entienda, y actualizar la pantalla en milisegundos cada vez que guardas un cambio (sin que tú tengas que presionar F5).
* **pnpm:** Es tu "gestor de paquetes". Es el reemplazo moderno y ultrarrápido de las antiguas etiquetas `<script>`. Si necesitas instalar una librería (por ejemplo, para hacer gráficas), le dices a `pnpm` que la descargue. Es mucho más rápido y ligero que el clásico `npm`.
* **ESLint:** Es tu "corrector ortográfico" de código. Mientras escribes, ESLint te subrayará en rojo si estás cometiendo un error o haciendo una mala práctica. Es como tener a un programador Senior revisando tu código en tiempo real.
* **React 19:** La versión más reciente del motor principal, que viene con mejoras de rendimiento brutales.

#### Instrucciones paso a paso (¡Hazlo en tu terminal!):

1. **Instala Node.js:** Ve a [[nodejs.org](https://nodejs.org/)](https://nodejs.org/) y descarga la versión LTS (18 o superior). Esto instalará Node y `npm` por defecto en tu computadora.
2. **Instala pnpm:** Como Node trae `npm` pero tú quieres usar `pnpm` (que es mejor), abre tu terminal e instálalo globalmente ejecutando:
```bash
npm install -g pnpm

```


3. **Crea tu proyecto con Vite:** Navega a la carpeta donde guardas tus proyectos y ejecuta:
```bash
pnpm create vite mi-proyecto-react --template react

```


4. **Entra a la carpeta e instala las dependencias:**
```bash
cd mi-proyecto-react
pnpm install

```


5. **¡Enciende el servidor!**
```bash
pnpm dev

```



La terminal te dará una dirección (usualmente `http://localhost:5173/`). Ábrela en tu navegador y verás el logo de Vite y React girando. Todo tu código vivirá en la carpeta `src/`. ¡Ya tienes tu stack corriendo!

---
¡Tienes toda la razón y es una excelente observación! Me emocioné tanto mostrando los componentes que me salté **el pegamento mágico** que une el mundo clásico de HTML con el nuevo mundo de React.

Para un desarrollador Junior que viene de jQuery, entender cómo React "se inyecta" en el navegador es un momento "¡Ajá!" fundamental.

Vamos a insertar este paso crucial justo antes de empezar a escribir código en `App.jsx`.

---

### Paso 2: JSX (HTML dentro de tu JavaScript)

Ve a `src/App.jsx` y borra todo. Vamos a empezar de cero.
En React escribes la vista (HTML) y la lógica (JS) en el mismo lugar usando JSX.

**La Analogía con jQuery:**
En lugar de crear un `div` vacío en HTML y luego llenarlo desde un archivo `scripts.js` usando `$('#miDiv').html('<h1>Hola</h1>')`, en React escribes el HTML directamente dentro de una función de JavaScript.

```jsx
// src/App.jsx
export default function App() {
  const nombre = "Desarrollador"; // Lógica (JS)

  return (
    // Vista (HTML)
    <div>
      <h1>¡Hola, {nombre}!</h1>
      <p>Bienvenido a React 19 con Vite.</p>
    </div>
  );
}

```

*Nota: ESLint te vigilará. Si olvidas cerrar una etiqueta HTML como `</div>`, ESLint te marcará un error inmediatamente en tu editor (VS Code) antes de que vayas al navegador.*

---

### Paso 3: Componentes Funcionales (Tus propios bloques de LEGO)

Ya no pensamos en "páginas", pensamos en "componentes". Un componente es una función de JS que devuelve un pedazo de interfaz.

```jsx
// 1. Creamos nuestro componente de "Tarjeta"
function Tarjeta() {
  return (
    <div className="tarjeta" style={{ border: '1px solid gray', padding: '10px' }}>
      <h2>Soy una Tarjeta</h2>
      <button>Clic aquí</button>
    </div>
  );
}

// 2. Lo usamos en nuestra aplicación principal
export default function App() {
  return (
    <main>
      <h1>Mi primer Dashboard</h1>
      {/* Podemos usar la Tarjeta tantas veces como queramos */}
      <Tarjeta />
      <Tarjeta />
    </main>
  );
}

```

---

### Paso 4: Props (Haciendo tus componentes dinámicos)

Si usas la `<Tarjeta />` dos veces, ambas dirán "Soy una Tarjeta". Para pasarles datos diferentes, usamos **Props** (Propiedades). Piensa en las props como los atributos de las etiquetas HTML (`src`, `href`, `class`).

```jsx
// La función recibe un objeto llamado "props"
function Tarjeta(props) {
  return (
    <div style={{ border: '1px solid gray', padding: '10px', margin: '5px' }}>
      {/* Usamos llaves {} para leer las variables */}
      <h2>{props.titulo}</h2>
      <p>{props.descripcion}</p>
    </div>
  );
}

export default function App() {
  return (
    <main>
      <h1>Mi primer Dashboard</h1>
      {/* Le pasamos la información como atributos */}
      <Tarjeta titulo="Ventas" descripcion="Has vendido 50 artículos" />
      <Tarjeta titulo="Visitas" descripcion="Tienes 1200 visitas hoy" />
    </main>
  );
}

```

---

### Paso 5: El Método `.map()` (Reemplazando a `$.each()`)

En jQuery, si recibías 10 usuarios de una base de datos, hacías un bucle `$.each()` y construías strings de HTML pegándolos con `.append()`.

En React 19, usamos el método `.map()` nativo de JavaScript para transformar un arreglo de datos en un arreglo de componentes JSX.

```jsx
// Simulamos datos que vienen de una API
const usuarios = [
  { id: 1, nombre: "Juan", rol: "Admin" },
  { id: 2, nombre: "María", rol: "Editor" },
  { id: 3, nombre: "Pedro", rol: "Lector" }
];

function FilaUsuario({ nombre, rol }) { // Desestructuramos las props directo aquí
  return (
    <li>
      <strong>{nombre}</strong> - <span>{rol}</span>
    </li>
  );
}

export default function App() {
  return (
    <div>
      <h2>Lista de Usuarios</h2>
      <ul>
        {/* Iteramos sobre el arreglo de usuarios */}
        {usuarios.map(usuario => (
          // OJO: Siempre que uses map(), React te pedirá la prop "key"
          // Es un identificador único para que React (el Virtual DOM) sepa quién es quién
          <FilaUsuario 
            key={usuario.id} 
            nombre={usuario.nombre} 
            rol={usuario.rol} 
          />
        ))}
      </ul>
    </div>
  );
}

```

### Resumen de tu avance con tu nuevo Stack:

1. Usaste **pnpm** para instalar todo rapidísimo.
2. Usaste **Vite** para levantar un servidor que compila tus cambios al instante.
3. Entendiste que **ESLint** te cuidará la espalda si escribes mal el código.
4. Escribiste **JSX** puro y limpio, usando **Componentes**, pasando **Props** e iterando listas con `.map()`.

¡Este es el flujo de trabajo de un profesional en 2024/2026! Juega un poco con estos códigos en tu `App.jsx`. Cuando te sientas cómodo construyendo vistas estáticas con componentes, avísame y pasaremos a la **Fase 2: Interactividad**, donde reemplazaremos el viejo `$().on('click')` con los **Hooks de React 19**.

¡Excelente aporte! Configurar tu editor de código adecuadamente es como pasar de usar un destornillador manual a un taladro eléctrico. Dado que estás usando herramientas de código abierto y privacidad, apostar por **Open VSX** (el registro de extensiones open-source usado por editores como VSCodium o Cursor) es una gran decisión.

Vamos a insertar un paso intermedio en nuestra ruta, justo después de instalar tu stack y antes de empezar a programar.

---

### Equipando tu Editor (Tus nuevas herramientas en Open VSX)

**La Analogía con jQuery:** Antes, tu editor era básicamente un bloc de notas glorificado donde tú debías recordar cerrar cada etiqueta `</div>` y revisar que no faltara un punto y coma. Ahora, tu editor se convierte en un "Asistente Senior" que escribe por ti y te corrige en tiempo real.

Busca e instala estas extensiones directamente en el panel de extensiones de tu editor (todas están disponibles en el registro de Open VSX). Las incluyo con su ID exacto para que no te confundas con clones:

* **1. ESLint (`dbaeumer.vscode-eslint`)**
* **¿Por qué la necesitas?** Obligatoria para el stack que elegimos. Dado que instalaste ESLint con `pnpm`, esta extensión es la que conecta esa herramienta con tu editor. En lugar de enterarte de tus errores en la terminal, te subrayará en rojo tus fallos en React *mientras escribes*.


* **2. Prettier - Code formatter (`esbenp.prettier-vscode`)**
* **¿Por qué la necesitas?** En React, el HTML (JSX) y el JavaScript viven juntos, lo que puede hacer que el código se vea desordenado muy rápido. Prettier acomoda tus tabulaciones, saltos de línea y comillas mágicamente cada vez que guardas el archivo (Ctrl+S). *Nota: Asegúrate de configurarlo como tu formateador predeterminado.*


* **3. ES7+ React/Redux/React-Native snippets (`dsznajder.es7-react-js-snippets`)**
* **¿Por qué la necesitas?** Es la extensión más descargada para React. En lugar de escribir toda la estructura de un componente funcional manualmente, simplemente escribes `rfc` (React Functional Component) y presionas Tabulador. ¡Boom! Te crea toda la plantilla del componente al instante.


* **4. Auto Rename Tag (`formulahendry.auto-rename-tag`)**
* **¿Por qué la necesitas?** Escribir JSX implica manipular muchas etiquetas HTML. Si tienes un `<div>` y decides que ahora debe ser un `<section>`, al cambiar la etiqueta de apertura, esta extensión cambia automáticamente la de cierre. Te ahorrará horas de buscar etiquetas desparejadas.


* **5. Vite (`antfu.vite`)**
* **¿Por qué la necesitas?** Creada por uno de los core-team de Vite (Anthony Fu). Te permite iniciar el servidor, inspeccionar tu configuración de `vite.config.js` y manejar tu proyecto de Vite directamente desde la barra de estado de tu editor sin tener que escribir comandos en la terminal todo el tiempo.



---

### Un pequeño truco de configuración (Settings.json)

Para que la magia funcione sola, abre la configuración de tu editor (busca "Preferences: Open Settings (JSON)") y asegúrate de tener estas líneas:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
  },
  "vite.buildCommand": "pnpm run build",
  "vite.devCommand": " pnpm dev",
  "editor.linkedEditing": true,
}

```

*Esto hará que al presionar "Guardar", Prettier ordene tu código visualmente y ESLint corrija automáticamente las malas prácticas que pueda (como variables sin usar).*

Teniendo ya tu stack levantado con Vite + pnpm, tu mente entendiendo el Virtual DOM, y ahora tu editor armado hasta los dientes con estas extensiones... tienes literalmente el entorno de desarrollo que usamos los profesionales en el día a día.