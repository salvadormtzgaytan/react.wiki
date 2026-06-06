¡Llegamos a un punto de inflexión espectacular! En la **Fase 3**, vamos a transformar tus componentes sueltos en una aplicación web real, navegable y completa.

### El Concepto: ¿Qué es una Single Page Application (SPA)?

**La Analogía con jQuery / Web Clásica:**
Antes, tu sitio web era un conjunto de archivos físicos: `index.html`, `contacto.html`, `perfil.html`. Cuando el usuario hacía clic en un enlace `<a href="perfil.html">`, el navegador destruía completamente la página actual, la pantalla parpadeaba en blanco, viajaba al servidor, y descargaba todo el nuevo HTML, CSS y JS desde cero. A esto se le llama **Multi-Page Application (MPA)**.

**El Enfoque React (SPA):**
En React, hacemos **Single Page Applications**. Literalmente solo existe un archivo: `index.html` (el que vimos en la Fase 1.5).

Imagina que tu aplicación web es como un **Televisor**, y los componentes son los **Canales**. Cuando cambias de canal, no compras un televisor nuevo; simplemente apagas la imagen actual y dibujas la nueva imagen en la misma pantalla.

React hace exactamente eso: intercepta el clic del usuario, actualiza la URL en el navegador (para que parezca que cambiaste de página), pero por debajo, simplemente "desmonta" (borra) el componente actual y "monta" (dibuja) el nuevo componente sin recargar la página web. ¡Es instantáneo!

Para lograr esta magia, necesitamos una herramienta externa. La estándar de la industria se llama **React Router**. Vamos a implementarla paso a paso.

---

### Paso 1: Instalar React Router

Abre tu terminal, asegúrate de estar en la carpeta de tu proyecto (y de que tu servidor esté apagado presionando `Ctrl + C`), e instala la librería usando `pnpm`:

```bash
pnpm add react-router-dom

```

*Vuelve a encender tu servidor con `pnpm dev`.*

---

### Paso 2: Organizar tus "Páginas"

En React, una "Página" no es más que un componente de React normal, pero por convención, los separamos de las piececitas pequeñas (como botones o inputs) para mantener el orden.

Crea una nueva carpeta llamada `src/pages/` y agrega dos archivos:

**1. `src/pages/Inicio.jsx**`

```jsx
export default function Inicio() {
  return (
    <div>
      <h2>Página de Inicio 🏠</h2>
      <p>Bienvenido a nuestra Single Page Application. Esta es la pantalla principal.</p>
    </div>
  );
}

```

**2. `src/pages/Perfil.jsx**`

```jsx
export default function Perfil() {
  return (
    <div>
      <h2>Mi Perfil 👤</h2>
      <p>Aquí se mostrarán todos los datos del usuario logueado.</p>
    </div>
  );
}

```

---

### Paso 3: Configurar el Enrutador (El "Televisor")

Para que las rutas funcionen, toda nuestra aplicación debe estar "envuelta" por el enrutador de React Router. Esto le da a React el poder de leer la barra de direcciones de tu navegador (la URL).

Vamos a tu archivo inyector, el **`src/main.jsx`**, y lo modificamos así:

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
// 1. Importamos BrowserRouter
import { BrowserRouter } from 'react-router-dom'; 
import App from './App.jsx';

const root = document.getElementById('root');

createRoot(root).render(
  <StrictMode>
    {/* 2. Envolvemos nuestra <App /> con el enrutador */}
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
);

```

---

### Paso 4: Definir las Rutas y la Navegación en `App.jsx`

Ahora viene la parte divertida. Vamos a configurar `App.jsx` para que muestre `<Inicio />` cuando la URL sea `/`, y muestre `<Perfil />` cuando la URL sea `/perfil`.

Copia y pega este código en **`src/App.jsx`**:

```jsx
// 1. Importamos las herramientas de React Router
import { Routes, Route, Link } from 'react-router-dom';

// 2. Importamos nuestras "Páginas"
import Inicio from './pages/Inicio';
import Perfil from './pages/Perfil';

export default function App() {
  return (
    <div style={{ padding: '20px', fontFamily: 'sans-serif' }}>
      <h1>Mi Primera SPA en React 🚀</h1>
      
      {/* --- MENÚ DE NAVEGACIÓN --- */}
      <nav style={{ padding: '15px', background: '#f0f0f0', marginBottom: '20px' }}>
        {/* ¡MUY IMPORTANTE! En React ya NO usamos <a href="..."> */}
        <Link to="/" style={{ marginRight: '15px', textDecoration: 'none', color: 'blue' }}>
          Ir a Inicio
        </Link>
        <Link to="/perfil" style={{ textDecoration: 'none', color: 'blue' }}>
          Ir a Perfil
        </Link>
      </nav>

      {/* --- MOTOR DE RUTAS --- */}
      {/* <Routes> es el contenedor donde se dibujará la página correspondiente */}
      <div style={{ border: '2px dashed gray', padding: '20px' }}>
        <Routes>
          {/* Si la ruta es "/" dibuja el componente <Inicio /> */}
          <Route path="/" element={<Inicio />} />
          
          {/* Si la ruta es "/perfil" dibuja el componente <Perfil /> */}
          <Route path="/perfil" element={<Perfil />} />

          {/* El comodín "*" atrapa cualquier URL que no exista (Error 404) */}
          <Route path="*" element={<h2 style={{ color: 'red' }}>Error 404: Página no encontrada ❌</h2>} />
        </Routes>
      </div>

    </div>
  );
}

```

---

### El momento "¡Ajá!" para tu mente de jQuery:

Ve a tu navegador y haz clic en los enlaces de "Ir a Inicio" e "Ir a Perfil". Observa dos cosas fundamentales:

1. **La barra de direcciones cambia** (`http://localhost:5173/perfil`).
2. **El botón de "Recargar" de tu navegador NUNCA gira.** La página no parpadea.

**¿Por qué usamos `<Link to="...">` en lugar de `<a href="...">`?**
Si usas la etiqueta `<a>` clásica de HTML, el navegador intentará hacer su comportamiento por defecto: destruir la página actual e ir al servidor a buscar el archivo `/perfil`. ¡Pero ese archivo no existe! Solo existe `index.html`.
La etiqueta `<Link>` de React Router es mágica: previene el comportamiento por defecto del navegador (`e.preventDefault()`, tal como hacías en jQuery), cambia el texto de la URL en la barra superior usando JavaScript nativo, y le avisa a `<Routes>`: *"Oye, la URL cambió, dibuja el componente correspondiente"*.

### Un pequeño reto para ti:

Prueba escribir una URL inventada en tu navegador, por ejemplo `http://localhost:5173/cualquier-cosa`. Verás cómo automáticamente entra en acción la ruta con el comodín `path="*"` y te muestra el Error 404. ¡Incluso manejar rutas inexistentes es declarativo!

Con esta fase completada, acabas de dar el salto final. Pasaste de "escribir scripts en una página" a **"crear aplicaciones de software completas en el navegador"**.

Si todo funciona correctamente y entiendes el concepto de "Montar y Desmontar" vistas en lugar de recargar páginas, avísame y pasaremos a la **Fase 4: Arquitectura de Datos y Estado Global**, donde resolveremos el problema de: *"¿Cómo le paso la foto del usuario desde el `<Menu />` hasta la página de `<Perfil />` sin volverme loco?"*