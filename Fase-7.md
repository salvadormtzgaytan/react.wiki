Esta es la **Fase 7: Testing de APIs con MSW (Mock Service Worker)**.

Como desarrollador senior, te diré esto: la mayoría de los tests en React fallan no por lógica del componente, sino por problemas con las llamadas de red (timeout, API caída, datos incorrectos).

### La Analogía: El "Chef Falso"

Imagina que eres el dueño de un restaurante (tu aplicación React). Tienes un **Chef** (tu backend/API) que cocina los platos.

* **Sin MSW:** Cada vez que quieres probar si el plato sale bien, tienes que pedirle al Chef que cocine. Si el Chef está durmiendo, está enfermo o se quedó sin ingredientes, tu prueba falla. Esto no es eficiente.
* **Con MSW:** Contratas a un **"Chef Falso"** (el Mock Service Worker) que se para justo antes de que el pedido llegue a la cocina real. Cuando el cliente hace un pedido (`fetch('/api/user')`), el Chef Falso interviene: *"¡Déjamelo a mí!"* y entrega un plato pre-cocinado idéntico al que haría el real.

**Ventaja:** Tus pruebas son rápidas, 100% deterministas (siempre responden igual) y no necesitas internet.

---

### Paso a paso: Implementando MSW

Vamos a preparar tu entorno.

#### 1. Instalación

En tu terminal:

```bash
pnpm add -D msw

```

#### 2. Definir los "Handlers" (El recetario del Chef Falso)

Crea una carpeta `src/mocks` y dentro un archivo `handlers.ts`. Aquí defines qué responder cuando ocurra una petición.

```typescript
// src/mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/usuario', () => {
    return HttpResponse.json({
      id: 1,
      nombre: 'Usuario de Prueba',
      email: 'test@ejemplo.com'
    });
  }),
];

```

#### 3. Configurar el servidor de test

Ahora, crea `src/mocks/server.ts`. Este es el motor que intercepta las peticiones.

```typescript
// src/mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);

```

#### 4. Conectar con Vitest

Necesitamos que Vitest encienda el servidor antes de las pruebas y lo apague al terminar. Abre tu archivo `src/test/setup.ts` (que creamos en la fase anterior) y actualízalo:

```typescript
// src/test/setup.ts
import { expect, afterEach, beforeAll, afterAll } from 'vitest';
import { cleanup } from '@testing-library/react';
import * as matchers from '@testing-library/jest-dom/matchers';
import { server } from '../mocks/server'; // Importa el server

expect.extend(matchers);

// Configuramos MSW para escuchar en todos los tests
beforeAll(() => server.listen());
afterEach(() => {
  server.resetHandlers(); // Resetea los handlers para que no se mezclen entre tests
  cleanup();
});
afterAll(() => server.close()); // Cierra el server al terminar

```

---

### Ejemplo de un test real: `UserProfile.test.tsx`

Supongamos que tienes un componente que carga datos al montar:

```tsx
// src/components/UserProfile.tsx
import { useEffect, useState } from 'react';

export const UserProfile = () => {
  const [user, setUser] = useState<{ nombre: string } | null>(null);

  useEffect(() => {
    fetch('/api/usuario')
      .then((res) => res.json())
      .then((data) => setUser(data));
  }, []);

  if (!user) return <div>Cargando...</div>;
  return <h1>{user.nombre}</h1>;
};

```

Ahora, la prueba que demuestra que **esto funciona sin backend real**:

```tsx
// src/components/UserProfile.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { UserProfile } from './UserProfile';

describe('UserProfile', () => {
  it('debe renderizar el nombre del usuario después de cargar', async () => {
    render(<UserProfile />);

    // 1. Verificamos el estado de carga
    expect(screen.getByText(/Cargando.../i)).toBeInTheDocument();

    // 2. Esperamos a que los datos aparezcan (MSW interceptó el fetch)
    await waitFor(() => {
      expect(screen.getByText('Usuario de Prueba')).toBeInTheDocument();
    });
  });
});

```

### ¿Por qué hacer esto (y no usar `vi.mock('axios')`)?

Muchos juniors cometen el error de hacer `vi.mock('axios')` para simular la petición.

* **El problema de `vi.mock`:** Estás probando tu librería de red, no tu aplicación. Si cambias de `axios` a `fetch` o `React Query`, ¡tendrás que reescribir todos tus tests!
* **La ventaja de MSW:** Como intercepta a nivel de red, a tu componente no le importa si usas `fetch`, `axios` o `superagent`. Si cambias la librería, **tus tests siguen pasando igual**. Es mucho más robusto.

### Tu Misión

Elige un componente que consuma datos de una API (o crea uno sencillo de prueba) y escribe su test usando este patrón de MSW.

**Consejo PRO:** Si necesitas probar un escenario de error (ej. qué pasa si el servidor responde 500), no necesitas cambiar tu código, solo añade un handler temporal en ese test específico:

```typescript
// Dentro de tu archivo de test, puedes sobreescribir el comportamiento:
import { server } from '../mocks/server';
import { http, HttpResponse } from 'msw';

it('muestra mensaje de error cuando la API falla', async () => {
  server.use(
    http.get('/api/usuario', () => new HttpResponse(null, { status: 500 }))
  );
  
  render(<UserProfile />);
  // ... verifica que salga el texto "Error al cargar"
});

```
## Posibles ajustes

El error en `src/components/UserProfile.test.tsx` (y posiblemente en la integración con tu editor/IDE) se debía a dos motivos principales:

1. **Falta de integración de tipos de `@testing-library/jest-dom` con Vitest:**
   En [setup.ts](src/test/setup.ts) se estaba haciendo `expect.extend(matchers)` manualmente, pero esto no registraba correctamente los tipos en TypeScript/IDE para el método `.toBeInTheDocument()`. Lo hemos solucionado importando directamente `@testing-library/jest-dom/vitest`, que extiende automáticamente los métodos de aserción (`Assertion`) de Vitest.

2. **Ausencia de un archivo de configuración de TypeScript (`tsconfig.json`):**
   El proyecto contenía archivos `.ts` y `.tsx`, pero no tenía un archivo `tsconfig.json` en la raíz. Sin este archivo, tu editor/IDE no sabe cómo procesar la sintaxis de JSX (`react-jsx`), resolver importaciones de TypeScript ni cargar los tipos globales como `vitest/globals` y `@testing-library/jest-dom`.
3. Para instalar la dependencia de desarrollo `typescript` utilizando `pnpm`, ejecuté el siguiente comando en la terminal:

```bash
pnpm add -D typescript
```

El parámetro `-D` (o `--save-dev`) le indica a `pnpm` que guarde el paquete dentro de la sección `"devDependencies"` de tu [package.json](package.json), ya que TypeScript solo se necesita durante el desarrollo (compilación, linting y tipado) y no en producción.

Una vez instalado, para validar y verificar que el compilador no encuentre ningún error de tipado en el proyecto, ejecuté:

```bash
pnpm exec tsc --noEmit
```

* **`pnpm exec`**: Permite ejecutar binarios locales de paquetes instalados en `node_modules` (en este caso, el compilador de TypeScript `tsc`).
* **`--noEmit`**: Le indica al compilador que solo realice la validación de tipos y muestre los errores en consola, sin generar los archivos compilados `.js` de salida.

### Cambios realizados:
* He modificado [setup.ts](src/test/setup.ts) para usar la integración nativa de tipos de `@testing-library/jest-dom/vitest` y he eliminado las variables sin usar.
* He creado un archivo [tsconfig.json](/tsconfig.json) en la raíz del proyecto configurado adecuadamente para React + Vite + Vitest.
* He instalado la dependencia de desarrollo `typescript` utilizando `pnpm` para que el compilador y validador de tipos funcionen correctamente.

Todos los tests pasan con éxito (`pnpm test`) y la compilación/verificación de tipos finaliza sin errores (`pnpm exec tsc --noEmit`).