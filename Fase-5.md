Fase 5: Consumo de APIs Avanzado con React Query

¡Felicidades! Has llegado al nivel donde las aplicaciones web dejan de ser simples páginas estáticas y se convierten en aplicaciones dinámicas reales.

### El Problema: "El infierno del `useEffect`"

En la época de jQuery, hacías `$.ajax` dentro de un evento y, si salía bien, actualizabas el DOM. En React, la forma "junior" de hacer esto es usar `useEffect` y `fetch` dentro de un componente. Pero esto trae problemas:

* ¿Cómo manejo el estado de carga (`loading`)?
* ¿Cómo manejo los errores (`error`)?
* ¿Qué pasa si el usuario sale de la página y vuelve? (El `fetch` se vuelve a disparar, desperdiciando datos).

**React Query (TanStack Query)** es la herramienta estándar de la industria. Imaginalo como **tu asistente personal de datos**: tú le das la dirección de la API, y él se encarga de guardar los datos en caché, reintentar si falla, mostrar el estado de carga y actualizarse cuando es necesario.

---

### Paso 1: Instalación

Detén tu servidor (`Ctrl + C`) y en la terminal ejecuta:

```bash
pnpm add @tanstack/react-query

```

### Paso 2: Configurar el Proveedor (en `main.jsx`)

React Query necesita un "contexto" global para funcionar. Vamos a modificar tu `src/main.jsx` para envolver tu aplicación:

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App.jsx';
import { UserProvider } from './context/UserContext.jsx'; // Si lo usaste
// 1. Importa los componentes de React Query
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

// 2. Crea la instancia del cliente
const queryClient = new QueryClient();

const root = document.getElementById('root');

createRoot(root).render(
  <StrictMode>
    <BrowserRouter>
      {/* 3. Envolvemos toda la app con el QueryClientProvider */}
      <QueryClientProvider client={queryClient}>
        <UserProvider>
          <App />
        </UserProvider>
      </QueryClientProvider>
    </BrowserRouter>
  </StrictMode>,
);

```

### Paso 3: Crear la nueva página de `Posts`

Vamos a crear una nueva página para que no pierdas tus ejemplos anteriores. Crea el archivo `src/pages/Posts.jsx`:

```jsx
import { useQuery } from '@tanstack/react-query';

// Esta es la función que realmente va a Internet por los datos
const fetchPosts = async () => {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
  if (!res.ok) throw new Error('Error al cargar datos');
  return res.json();
};

export default function Posts() {
  // Aquí ocurre la magia: React Query maneja el estado por ti
  const { data, isLoading, error } = useQuery({
    queryKey: ['posts'], // El "nombre" único de estos datos
    queryFn: fetchPosts  // La función que los trae
  });

  if (isLoading) return <h2>Cargando Posts... (El asistente está trabajando)</h2>;
  if (error) return <h2>Error: {error.message}</h2>;

  return (
    <div>
      <h2>Lista de Posts (Consumo de API)</h2>
      {data.map(post => (
        <div key={post.id} style={{ borderBottom: '1px solid #ccc', marginBottom: '10px' }}>
          <h3>{post.title}</h3>
          <p>{post.body}</p>
        </div>
      ))}
    </div>
  );
}

```

### Paso 4: Agregar la nueva ruta en `App.jsx`

Ahora, edita tu archivo `App.jsx` para incluir este nuevo enlace sin romper lo que ya tenías:

```jsx
import { Routes, Route, Link } from "react-router-dom";
import Inicio from "./pages/Inicio";
import Perfil from "./pages/Perfil";
import Posts from "./pages/Posts"; // Importamos la nueva página
import Menu from "./components/Menu";

export default function App() {
  return (
    <div style={{ padding: "20px", fontFamily: "sans-serif" }}>
      <h1>Mi Primera SPA en React 🚀</h1>
      <nav style={{ padding: "15px", background: "#f0f0f0", marginBottom: "20px" }}>
        <Link to="/" style={{ marginRight: "15px" }}>Inicio</Link>
        <Link to="/perfil" style={{ marginRight: "15px" }}>Perfil</Link>
        <Link to="/posts" style={{ color: "green" }}>Ver Posts (API)</Link>
      </nav>

      <div style={{ border: "2px dashed gray", padding: "20px" }}>
        <Routes>
          <Route path="/" element={<Inicio />} />
          <Route path="/perfil" element={<Perfil />} />
          <Route path="/posts" element={<Posts />} /> {/* Nueva ruta */}
          <Route path="*" element={<h2>404</h2>} />
        </Routes>
      </div>
    </div>
  );
}

```

---

### ¿Por qué esto es el camino a "Experto"?

1. **Declarativo vs Imperativo:** * **JQuery:** "Ve a esta URL, si obtienes una respuesta, haz X, si falla, haz Y, oculta el spinner". (Imperativo: tú dices *cómo* hacer cada paso).
* **React Query:** "Esta es mi función para traer datos, tú encárgate del resto". (Declarativo: tú describes *qué* quieres).


2. **Caché Automática:** Si navegas de `Posts` a `Inicio` y regresas a `Posts`, notarás que **no hay carga**. React Query recuerda que ya bajó esos datos y los muestra al instante. ¡Esto es lo que hace que una web se sienta ultra rápida!
3. **Sincronización:** Si intentas abrir la misma página en dos pestañas diferentes, React Query sincroniza los datos automáticamente entre ambas.

**Tu misión ahora:**
Intenta cambiar el `_limit=5` en la URL de `Posts.jsx` por `_limit=10` y observa cómo cambia el resultado sin tener que recargar toda la página.

¿Sientes la diferencia de velocidad? ¡Ya estás dominando la gestión de estado y datos de una aplicación real! Cuando estés listo, dime y podemos pasar a la **Fase 6: Introducción a TypeScript**, para dejar de escribir código JavaScript "adivinando" qué tipo de dato tiene cada variable.