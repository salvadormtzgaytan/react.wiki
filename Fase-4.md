¡Llegamos a las grandes ligas! En esta **Fase 4**, vamos a resolver el problema número uno que tienen las aplicaciones cuando empiezan a crecer.

### El Problema: "Prop Drilling" (El Infierno de las Props)

**La Analogía con jQuery:**
En jQuery, si querías saber el nombre del usuario logueado en cualquier parte de tu código, hacías trampa: guardabas el nombre en una variable global (`window.usuarioLogueado = "Carlos"`) o en un `input` oculto en el HTML (`<input type="hidden" id="user" value="Carlos">`).

En React, **las variables globales tradicionales son una mala práctica**, porque si cambian, React no se entera y no actualiza la pantalla. Como aprendiste en la Fase 1, la forma de pasar datos en React es de un componente Padre a un Hijo usando **Props**.

Pero, ¿qué pasa si tu componente `<App />` tiene los datos del usuario, y necesitas mostrarlos dentro de un componente `<Avatar />` que está dentro de un `<MenuLateral />` que está dentro de un `<Layout />`?

Tendrías que pasar la prop `usuario` por todos esos niveles intermedios, incluso si esos componentes no la necesitan. A esto se le llama **Prop Drilling** (Perforación de Props).

Para solucionar esto, tenemos dos caminos profesionales. Vamos paso a paso.

---

### Paso 1: La Solución Nativa (React Context API)

Imagina que Context API es un **teletransportador de datos**. Te permite crear un "almacén" de información que envuelve a tu aplicación, y cualquier componente, sin importar qué tan profundo esté, puede "enchufarse" a ese almacén y leer los datos directamente.

Vamos a crear un Contexto para guardar los datos de nuestro usuario.

**1. Creamos el almacén (Crea la carpeta `src/context/` y el archivo `UserContext.jsx`)**

```jsx
import { createContext, useState } from 'react';

// 1. Creamos el "Teletransportador" (El Contexto)
export const UserContext = createContext();

// 2. Creamos un componente "Proveedor" que envolverá a nuestra app
export function UserProvider(props) {
  // Aquí guardamos el estado global
  const [usuario, setUsuario] = useState({ nombre: "Invitado", logueado: false });

  // Función para simular un login
  const iniciarSesion = (nombre) => {
    setUsuario({ nombre: nombre, logueado: true });
  };

  const cerrarSesion = () => {
    setUsuario({ nombre: "Invitado", logueado: false });
  };

  // 3. Empaquetamos todo lo que queremos compartir
  const valorACompartir = {
    usuario,
    iniciarSesion,
    cerrarSesion
  };

  return (
    // Proveemos este valor a cualquier componente hijo (props.children)
    <UserContext.Provider value={valorACompartir}>
      {props.children}
    </UserContext.Provider>
  );
}

```

**2. Envolvemos nuestra App en `src/main.jsx**`
Para que la magia global funcione, debemos ir a nuestro inyector principal y envolver la `<App />`.

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom'; 
import App from './App.jsx';
// Importamos nuestro Proveedor
import { UserProvider } from './context/UserContext.jsx'; 

const root = document.getElementById('root');

createRoot(root).render(
  <StrictMode>
    <BrowserRouter>
      {/* Envolvemos la App con el UserProvider */}
      <UserProvider>
        <App />
      </UserProvider>
    </BrowserRouter>
  </StrictMode>,
);

```

**3. Consumimos los datos en cualquier parte (`src/components/PerfilBar.jsx`)**
Ahora, desde cualquier componente, podemos leer esos datos **sin usar props**. Solo necesitamos el hook `useContext`.

```jsx
import { useContext } from 'react';
import { UserContext } from '../context/UserContext';

export default function PerfilBar() {
  // ¡Nos conectamos al teletransportador y extraemos lo que necesitamos!
  const { usuario, iniciarSesion, cerrarSesion } = useContext(UserContext);

  return (
    <div style={{ background: '#333', color: 'white', padding: '10px' }}>
      <span>Usuario actual: {usuario.nombre}</span>
      
      {usuario.logueado ? (
        <button onClick={cerrarSesion} style={{ marginLeft: '10px' }}>Salir</button>
      ) : (
        <button onClick={() => iniciarSesion("Carlos Jr.")} style={{ marginLeft: '10px' }}>
          Entrar
        </button>
      )}
    </div>
  );
}

```

*¡Boom! Si integras `<PerfilBar />` en tu `App.jsx`, verás cómo puedes cambiar el estado global y cualquier componente conectado a ese contexto se actualizará al instante.*

---

### Paso 2: La Solución Moderna Profesional (Zustand 🐻)

Context API es nativo y excelente, pero cuando tu aplicación crece mucho y tienes docenas de estados globales (Carrito de compras, Temas, Notificaciones, Usuarios), los contextos se vuelven pesados de escribir y pueden causar problemas de rendimiento.

En el mundo de React empresarial, usamos librerías externas para manejar el estado global. Históricamente se usaba **Redux**, pero es notoriamente difícil de aprender. Hoy en día, la industria se ha movido a **Zustand** (palabra alemana para "Estado"). Es ridículamente fácil y potente.

**1. Instala Zustand en tu terminal (¡apaga el servidor primero!)**

```bash
pnpm add zustand

```

*Vuelve a encender con `pnpm dev`.*

**2. Crea tu "Store" Global (Crea la carpeta `src/store/` y el archivo `cartStore.js`)**
Con Zustand, no necesitas envolver tu `<App />` en un `Provider`. Solo creas un archivo y listo.

```javascript
import { create } from 'zustand';

// Creamos nuestro almacén global para un carrito de compras
export const useCartStore = create((set) => ({
  // 1. Nuestros datos (Estado inicial)
  productosCarrito: 0,

  // 2. Nuestras acciones (Funciones para modificar el estado)
  agregarAlCarrito: () => set((state) => ({ productosCarrito: state.productosCarrito + 1 })),
  
  vaciarCarrito: () => set({ productosCarrito: 0 })
}));

```

**3. Úsalo donde quieras (¡Así de simple!)**
Crea dos componentes distintos para probar que no están conectados por props, pero comparten la misma información.

**Archivo: `src/components/HeaderCarrito.jsx**`

```jsx
import { useCartStore } from '../store/cartStore';

export default function HeaderCarrito() {
  // Solo extraemos el número de productos
  const productosCarrito = useCartStore((state) => state.productosCarrito);

  return (
    <header style={{ background: 'orange', padding: '15px' }}>
      <h3>🛒 Carrito Global: {productosCarrito} items</h3>
    </header>
  );
}

```

**Archivo: `src/components/Catalogo.jsx**`

```jsx
import { useCartStore } from '../store/cartStore';

export default function Catalogo() {
  // Aquí extraemos las acciones
  const agregarAlCarrito = useCartStore((state) => state.agregarAlCarrito);
  const vaciarCarrito = useCartStore((state) => state.vaciarCarrito);

  return (
    <div style={{ border: '1px solid gray', padding: '20px', marginTop: '20px' }}>
      <h2>Catálogo de Zapatos</h2>
      <button onClick={agregarAlCarrito}>Añadir al carrito +</button>
      <button onClick={vaciarCarrito} style={{ marginLeft: '10px' }}>Vaciar Carrito</button>
    </div>
  );
}

```

**4. Pruébalo en `App.jsx**`
Abre tu `App.jsx` e importa estos dos componentes. Al hacer clic en el botón del `Catalogo`, ¡el `HeaderCarrito` se actualizará automáticamente aunque estén en partes completamente distintas de tu código!

---
Vamos a resolver el problema de la **foto del usuario** que debe sincronizarse entre el Menú (el `nav` de tu `App.jsx`) y la página de `<Perfil />`.

Aquí tienes los pasos exactos para integrar esto en tu proyecto manteniendo tu arquitectura.

### Paso 1: Instalar Zustand

En tu terminal, dentro de la carpeta del proyecto, ejecuta:

```bash
pnpm add zustand

```

### Paso 2: Crear el "Almacén" (Store)

Zustand no requiere "Providers" gigantes. Solo creamos un archivo que guarde los datos y las funciones para cambiarlos. Crea el archivo `src/store/userStore.js`:

```javascript
// src/store/userStore.js
import { create } from 'zustand';

// Definimos el almacén (store)
export const useUserStore = create((set) => ({
  // Estado inicial
  nombre: "Carlos Jr.",
  fotoUrl: "https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?auto=format&fit=crop&w=150&q=80",

  // Acciones (funciones para modificar el estado)
  cambiarFoto: (nuevaUrl) => set({ fotoUrl: nuevaUrl })
}));

```

### Paso 3: Extraer el Menú a un componente (Recomendado)

Para que tu `App.jsx` no sea un desorden, mueve el `<nav>` a su propio componente: `src/components/Menu.jsx`. Aquí **nos suscribimos** a Zustand:

```jsx
// src/components/Menu.jsx
import { Link } from 'react-router-dom';
import { useUserStore } from '../store/userStore'; // Importamos el store

export default function Menu() {
  // Nos suscribimos SOLO a lo que necesitamos
  const nombre = useUserStore((state) => state.nombre);
  const fotoUrl = useUserStore((state) => state.fotoUrl);

  return (
    <nav style={{ padding: "15px", background: "#f0f0f0", marginBottom: "20px", display: "flex", justifyContent: "space-between" }}>
      <div>
        <Link to="/" style={{ marginRight: "15px", textDecoration: "none", color: "blue" }}>Ir a Inicio</Link>
        <Link to="/perfil" style={{ textDecoration: "none", color: "blue" }}>Ir a Perfil</Link>
      </div>
      {/* El Menú se actualiza solo cuando cambia la foto en el store */}
      <img src={fotoUrl} alt="Avatar" style={{ width: "30px", height: "30px", borderRadius: "50%" }} />
    </nav>
  );
}

```

### Paso 4: Actualizar la página de `<Perfil />`

Ahora, la página de Perfil no necesita recibir props. Simplemente le dice al `store` que cambie la foto:

```jsx
// src/pages/Perfil.jsx
import { useUserStore } from '../store/userStore';

export default function Perfil() {
  const fotoUrl = useUserStore((state) => state.fotoUrl);
  const cambiarFoto = useUserStore((state) => state.cambiarFoto);

  const nuevaFoto = "https://images.unsplash.com/photo-1570295999919-56ceb5ecca61?auto=format&fit=crop&w=150&q=80";

  return (
    <div>
      <h2>Mi Perfil 👤</h2>
      <img src={fotoUrl} alt="Foto Grande" style={{ width: "100px", borderRadius: "50%" }} />
      <br />
      <button onClick={() => cambiarFoto(nuevaFoto)}>Cambiar foto</button>
    </div>
  );
}

```

### Paso 5: El `App.jsx` limpio

Ahora mira cómo tu archivo principal queda mucho más limpio y fácil de mantener:

```jsx
import { Routes, Route } from "react-router-dom";
import Inicio from "./pages/Inicio";
import Perfil from "./pages/Perfil";
import Menu from "./components/Menu"; // Importamos nuestro componente extraído

export default function App() {
  return (
    <div style={{ padding: "20px", fontFamily: "sans-serif" }}>
      <h1>Mi Primera SPA en React 🚀</h1>
      
      {/* Usamos el componente Menu en lugar del código nav hardcodeado */}
      <Menu />

      <div style={{ border: "2px dashed gray", padding: "20px" }}>
        <Routes>
          <Route path="/" element={<Inicio />} />
          <Route path="/perfil" element={<Perfil />} />
          <Route path="*" element={<h2 style={{ color: "red" }}>404</h2>} />
        </Routes>
      </div>
    </div>
  );
}

```

---

### Por qué esta solución es superior (El "porqué" para el Jr.)

1. **Sin "Prop Drilling":** Imagina que tienes 10 componentes anidados. Con Props, tendrías que pasar la foto por los 10. Con Zustand, el componente número 10 simplemente hace `const foto = useUserStore(...)` y listo.
2. **Rendimiento:** A diferencia de Context API (que puede hacer que toda tu app se repinte si no tienes cuidado), Zustand solo vuelve a renderizar los componentes que realmente usan el dato que cambió.
3. **Coherencia:** En jQuery, tenías que preocuparte de que los eventos estuvieran atados al DOM. Aquí, el dato (`fotoUrl`) vive en una "nube" compartida. No importa si navegas entre `/` o `/perfil`, el dato sobrevive a la navegación.

¡Esta es la forma profesional de gestionar estados globales en React 19 hoy en día! ¿Te das cuenta de cómo ahora tu `App.jsx` y tu enrutador se mantienen totalmente limpios de lógica de datos?

Ahora sí, ¿estamos listos para pasar a la **Fase 5: Consumo de APIs Avanzado con React Query**? Donde aprenderás cómo hacer que el navegador no tenga que pedirle datos al servidor cada vez que entras a una página (caché inteligente).