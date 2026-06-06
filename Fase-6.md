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

¿Te sientes listo para aplicar esto en tu proyecto o prefieres que veamos cómo configurar el `tsconfig.json` para que sea más o menos estricto? ¡La siguiente fase es **Testing**, donde TypeScript te salvará de horas de debugging!