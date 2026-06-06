¡Bienvenido a la **Fase 6: Introducción a TypeScript**!

Si has llegado hasta aquí, ya manejas los componentes, el estado global con Zustand y el consumo de APIs con React Query. Ahora vamos a añadir la "armadura" a tu código.

### La Analogía del Constructor

Imagina que JavaScript es como **escribir en una pizarra blanca**: puedes escribir lo que quieras, borrarlo, cambiarlo por un dibujo o por una lista de compras. Es rápido y flexible, pero si alguien borra una parte crucial, todo el sistema falla cuando intentas ejecutarlo.

TypeScript (TS) es como **tener un plano arquitectónico estricto**. Antes de que siquiera intentes construir una pared (ejecutar tu código), el "arquitecto" (el compilador de TypeScript) revisa que las medidas coincidan. Si intentas poner una puerta donde va una ventana, el compilador te grita un error *antes* de que construyas nada.

En términos técnicos: **JavaScript es de tipado dinámico** (el tipo de dato se descubre al ejecutar), **TypeScript es de tipado estático** (el tipo de dato se define antes de ejecutar).

---

### ¿Por qué dejar el "Anything goes" de JS por TypeScript?

Para un desarrollador que viene de jQuery, donde `$(variable).val()` funcionaba siempre que el selector fuera correcto, TypeScript puede sentirse restrictivo al principio. Pero en una aplicación grande:

1. **Intellisense (Autocompletado real):** Tu editor (VS Code) sabrá exactamente qué propiedades tiene tu objeto `usuario` en cuanto escribas `usuario.`. Ya no tendrás que mirar la consola o buscar la definición del objeto en otro archivo.
2. **Documentación viva:** La definición de tus tipos *es* la documentación. Si otro programador (o tú mismo en 6 meses) lee `interface User`, sabe exactamente qué datos esperar.
3. **Refactorización segura:** Si cambias `fotoUrl` por `avatarUrl`, TypeScript te marcará en rojo cada lugar de tu aplicación donde ese error romperá algo. En JS, esto sería buscar y reemplazar a ciegas.

---

### Los 3 Pilares que debes dominar

#### 1. Interfaces: El Contrato

Una `interface` define la "forma" que debe tener un objeto. Es el contrato que tus componentes deben cumplir.

```typescript
// src/types/user.ts
export interface User {
  id: number;
  nombre: string;
  email: string;
  activo: boolean;
  // El signo '?' hace que la propiedad sea opcional
  fotoUrl?: string; 
}

```

#### 2. Tipado de Props en Componentes

En React, ya no usas `PropTypes`. Ahora usas la interfaz para decirle al componente qué props debe recibir.

```tsx
// src/components/Avatar.tsx
interface AvatarProps {
  user: User; // Usamos nuestra interfaz
  size?: 'small' | 'large'; // Tipos literales (solo acepta estos dos strings)
}

export const Avatar = ({ user, size = 'small' }: AvatarProps) => {
  return <img src={user.fotoUrl} className={size} />;
};

```

#### 3. Generics: El "Comodín"

A veces, quieres que un componente o función trabaje con *cualquier* tipo, pero manteniendo la consistencia.

```typescript
// Una función que siempre devuelve un array del tipo que le pases
function convertirArray<T>(item: T): T[] {
  return [item];
}

const usuarios = convertirArray<User>(miUsuario);

```

---

### Taller: "TypeScript-izando" nuestro `userStore`

Vamos a tomar el código que escribimos en la Fase anterior con **Zustand** y hacerlo a prueba de balas con TypeScript.

#### Paso 1: Cambiar la extensión

Renombra tu archivo de `src/store/userStore.js` a `src/store/userStore.ts`.

#### Paso 2: Definir el Estado y las Acciones

```typescript
import { create } from 'zustand';

// 1. Definimos la forma de nuestro estado
interface UserState {
  nombre: string;
  fotoUrl: string;
  cambiarFoto: (nuevaUrl: string) => void; // Especificamos que recibe un string y no devuelve nada (void)
}

// 2. Aplicamos la interfaz al crear el store
export const useUserStore = create<UserState>((set) => ({
  nombre: "Carlos Desarrollador",
  fotoUrl: "https://images.unsplash.com/...",

  cambiarFoto: (nuevaUrl: string) => set({ fotoUrl: nuevaUrl })
}));

```

#### Paso 3: Aplicar en un Componente

Cuando importes este store en un componente (`.tsx`), TypeScript te obligará a usar los tipos correctamente. Si intentas pasar un número a `cambiarFoto`, el editor te mostrará un error inmediatamente: *"Argument of type 'number' is not assignable to parameter of type 'string'"*.

---

### Roadmap para dominar TS (en React)

Para dejar de escribir `any` (el "comodín" de TS que desactiva la seguridad, ¡evítalo a toda costa!), sigue este orden:

1. **Primitive types:** `string`, `number`, `boolean`, `null`, `undefined`.
2. **Object/Interface basics:** Cómo definir un objeto sencillo.
3. **Union Types:** `string | number` (la variable puede ser una u otra).
4. **React Hooks:** - `useState<User | null>(null)`
* `useRef<HTMLInputElement>(null)`


5. **Utility Types:** `Partial<User>`, `Pick<User, 'id' | 'nombre'>`.

### Tu Misión:

Toma el código de la Fase 4 (Zustand) y convierte todos los archivos de `.jsx` a `.tsx`.

* **Regla de oro:** No uses `any`. Si algo es difícil de tipar al principio, intenta ser explícito. Si la interfaz se vuelve muy compleja, divide y vencerás: crea interfaces pequeñas y combínalas.

¡La siguiente fase es **Testing**, donde TypeScript te salvará de horas de debugging!

¡Excelente decisión! La Fase de **Testing** es la frontera entre un "desarrollador que escribe código" y un "ingeniero que garantiza productos de calidad".

### ¿Qué es el Testing en React?

En la época de jQuery, tu proceso de "QA" (Control de Calidad) probablemente era: guardar cambios, recargar la página, hacer clic en el botón, revisar la consola y verificar visualmente que todo funcionara. Si hacías un cambio en otro módulo, tenías que volver a hacer clic manualmente para asegurar que no habías roto nada.

**El Testing automatizado es un robot que hace eso por ti en milisegundos.**

La analogía es la siguiente:
Imagina que construyes un coche.

* **Sin testing:** Construyes el motor, lo metes al chasis, pintas la carrocería y al final intentas encenderlo. Si no arranca, tienes que desarmar todo para saber qué parte falló.
* **Con testing:** Tienes un equipo de inspectores de calidad que revisan el pistón antes de instalarlo, revisan la transmisión por separado y prueban el sistema eléctrico antes de que se arme el coche completo. Si el motor falla, ya sabes que el pistón estaba mal desde el principio.

---

### Preparando el Terreno (Paso a paso)

Usaremos **Vitest** (es el estándar moderno, super rápido y hecho para Vite) y **React Testing Library** (RTL), que es la librería que nos permite interactuar con los componentes como si fuéramos un usuario real.

#### Paso 1: Instalar dependencias

En la terminal, ejecuta esto (asumiendo que usas `pnpm` como en los ejemplos anteriores):

```bash
pnpm add -D vitest jsdom @testing-library/react @testing-library/jest-dom

```

#### Paso 2: Configurar Vite

Necesitamos decirle a Vite que cuando ejecutemos pruebas, use un entorno similar al navegador (jsdom). Abre `vite.config.ts` y actualízalo así:

```typescript
/// <reference types="vitest" />
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts', // Crearemos este archivo abajo
  },
});

```

#### Paso 3: Configurar el Setup

Crea la carpeta `src/test` y dentro el archivo `src/test/setup.ts`:

```typescript
import { expect, afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';
import * as matchers from '@testing-library/jest-dom/matchers';

// Esto permite usar los "matchers" de jest-dom (ej. toBeInTheDocument)
expect.extend(matchers);

// Esto limpia el DOM después de cada prueba para que no interfieran entre sí
afterEach(() => {
  cleanup();
});

```

---

### Tu primera prueba funcional: "El Botón Saludo"

Vamos a crear un componente sencillo y luego lo probaremos.

#### 1. Crea el componente: `src/components/BotonSaludo.tsx`

```tsx
import { useState } from 'react';

export const BotonSaludo = () => {
  const [saludo, setSaludo] = useState('Hola');

  return (
    <button onClick={() => setSaludo('Adiós')}>
      {saludo}
    </button>
  );
};

```

#### 2. Crea la prueba: `src/components/BotonSaludo.test.tsx`

Nota la extensión `.test.tsx`. Vitest detectará este archivo automáticamente.

```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { BotonSaludo } from './BotonSaludo';

describe('Pruebas del componente BotonSaludo', () => {
  it('debe mostrar "Hola" al inicio', () => {
    render(<BotonSaludo />);
    const boton = screen.getByText('Hola');
    expect(boton).toBeInTheDocument();
  });

  it('debe cambiar el texto a "Adiós" al hacer clic', () => {
    render(<BotonSaludo />);
    const boton = screen.getByText('Hola');
    
    // Simulamos el clic del usuario
    fireEvent.click(boton);
    
    // Verificamos que ahora diga "Adiós"
    const nuevoBoton = screen.getByText('Adiós');
    expect(nuevoBoton).toBeInTheDocument();
  });
});

```

#### 3. Corre la prueba

Añade este script a tu `package.json`:

```json
"scripts": {
  "test": "vitest"
}

```

Y ejecuta:

```bash
pnpm test

```

Verás en la consola que el robot te dice: `✓ src/components/BotonSaludo.test.tsx (2)`. ¡Felicidades! Has validado tu lógica sin abrir el navegador.

---

### ¿Por qué esto es mejor que lo que hacías en jQuery?

1. **Validación de regresión:** Si en el futuro otro desarrollador cambia `BotonSaludo` y rompe la lógica del clic, al ejecutar `pnpm test` (o al hacer un `git push`), el sistema te avisará: *"¡Oye, el botón ya no dice Adiós!"*.
2. **Documentación:** Las pruebas explican qué se supone que hace el componente.
3. **Velocidad:** No necesitas cargar toda la página, esperar a que el CSS compile y navegar a la sección. Las pruebas se corren en una fracción de segundo.

### Consejos para el Jr.

* **No pruebes implementaciones, prueba comportamientos:** No pruebes si el estado `saludo` cambió (eso es interno). Prueba si el texto que el **usuario ve** cambió.
* **Empieza poco a poco:** No intentes cubrir el 100% de la aplicación mañana. Empieza probando los componentes más críticos (formularios, botones de acción).
* **`screen.debug()`:** Si tu prueba falla y no sabes por qué, escribe `screen.debug()` antes del error. El terminal te imprimirá cómo está viendo el HTML tu prueba en ese momento.

¡Excelente elección! Una vez que dominas el testing de componentes simples (como tu `BotonSaludo`), el siguiente gran paso para ser un desarrollador "Experto" es dominar el **testing de datos asíncronos**.

Probar componentes que consumen APIs puede ser un dolor de cabeza si intentas usar una API real: tus tests serán lentos, inestables (si la API se cae, tu test falla) y difíciles de manejar (datos cambiantes, autenticación, límites de tasa).

Aquí es donde entra **MSW (Mock Service Worker)**. A diferencia de otras herramientas que intentan "parchear" o mockear `fetch` o `axios` directamente, MSW intercepta las peticiones a nivel de red, lo cual hace que tus tests sean indistinguibles de una aplicación real.

### ¿Por qué MSW es el estándar de la industria?

* **No dependes de librerías:** Tu código de producción usa `fetch` o `axios` normalmente. No necesitas cambiar nada.
* **Realismo:** El componente "cree" que está hablando con un servidor real.
* **Reutilización:** Puedes compartir tus `handlers` (los mocks) tanto en los tests como en el navegador para el desarrollo local (usando el `browser worker`).

---

### Ruta para implementar MSW

#### 1. Instalación

En tu proyecto con Vite, instala MSW:

```bash
pnpm add -D msw

```

#### 2. Definir tus Handlers

Los "handlers" son funciones que le dicen a MSW: "Cuando veas una petición tipo `GET` a `/api/usuario`, responde con estos datos".

Crea un archivo, por ejemplo `src/mocks/handlers.ts`:

```typescript
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/user', () => {
    return HttpResponse.json({
      id: 'c7b3d8e0',
      name: 'John Maverick',
    });
  }),
];

```

#### 3. Configurar el servidor de test

Ahora necesitas inicializar el servidor de MSW para que sepa cuándo interceptar las peticiones durante la ejecución de los tests. Crea `src/mocks/server.ts`:

```typescript
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

// Configura el servidor con los handlers definidos
export const server = setupServer(...handlers);

```

#### 4. Integración en el ciclo de vida del test

Para que MSW sepa cuándo empezar y terminar de escuchar, debes configurar el servidor en tu setup de tests (por ejemplo, en `vitest.setup.ts`):

```typescript
import { server } from './src/mocks/server';
import { beforeAll, afterEach, afterAll } from 'vitest';

// 1. Escuchar antes de todos los tests
beforeAll(() => server.listen());

// 2. Resetear cualquier cambio en los handlers después de cada test
afterEach(() => server.resetHandlers());

// 3. Cerrar el servidor al finalizar
afterAll(() => server.close());

```

---

### Ejemplo de un test de componente con API

Supongamos que tienes un componente `UserProfile.tsx` que hace un `fetch` al montar:

```tsx
// src/components/UserProfile.tsx
export default function UserProfile() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch('/api/user')
      .then((res) => res.json())
      .then(setUser);
  }, []);

  if (!user) return <div>Cargando...</div>;
  return <div>Usuario: {user.name}</div>;
}

```

**Tu test (`UserProfile.test.tsx`):**

```tsx
import { render, screen } from '@testing-library/react';
import { expect, test } from 'vitest';
import UserProfile from './UserProfile';

test('muestra el nombre del usuario cargado desde la API', async () => {
  render(<UserProfile />);
  
  // Verificamos el estado inicial de carga
  expect(screen.getByText(/cargando/i)).toBeDefined();

  // Esperamos a que la petición (interceptada por MSW) termine
  const userName = await screen.findByText('Usuario: John Maverick');
  expect(userName).toBeDefined();
});

```

### Consejos para el "Experto"

1. **Tests de Error (El valor real):** La gran ventaja de MSW es que puedes forzar errores fácilmente para ver si tu UI los maneja bien.
```typescript
test('maneja error 500 de la API', async () => {
  server.use(
    http.get('/api/user', () => new HttpResponse(null, { status: 500 }))
  );
  render(<UserProfile />);
  // Aquí verificarías que tu componente muestra un mensaje de error adecuado
});

```


2. **No mockees librerías de red:** Evita usar `vi.mock('axios')` o similares. Mockear la capa de red con MSW es más robusto y menos propenso a errores cuando cambias librerías.
3. **Comparte los Handlers:** Si creas un archivo de mocks robusto, puedes usar esos mismos handlers en tu entorno de desarrollo, lo que te permite trabajar en el frontend aunque el backend aún no esté listo.
