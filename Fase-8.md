# Fase 8: CRUD Completo con FakeStore API + Tailwind CSS + Testing

> **Nivel:** Intermedio-Avanzado | **Prerequisito:** Fases 1–7 completadas  
> **Repositorio de práctica:** [salvadormtzgaytan/react](https://github.com/salvadormtzgaytan/react)  
> **API:** [fakestoreapi.com](https://fakestoreapi.com)

---

## 🎯 Objetivo de la Fase

Construir un módulo de administración de productos con CRUD completo, integrando todas las herramientas y patrones vistos en las fases anteriores bajo una arquitectura limpia, escalable y cubierta por tests.

---

## 📦 8.0 — Subtema: Tailwind CSS — Filosofía y Setup

> **Por qué antes de tocar el CRUD:** Tailwind cambia la forma en que piensas el estilo. Entenderlo primero evita mezclar paradigmas.

### 8.0.1 — ¿Qué es Tailwind y por qué importa?

Tailwind CSS es un framework **utility-first**: en lugar de escribir clases semánticas (`.button-primary`), usas clases atómicas que describen exactamente qué hace cada estilo (`bg-blue-600 text-white rounded-lg px-4 py-2`).

**Ventajas reales:**

- Eliminas el "naming problem" de CSS (¿cómo llamo esta clase?).
- El CSS final es pequeño porque solo incluye lo que usas (PurgeCSS automático en v4).
- La consistencia visual viene del sistema de diseño integrado (espaciado, colores, tipografía).
- Colocación: el estilo vive junto al markup, no en un archivo separado.

**La curva de aprendizaje:** Los primeros días el JSX se ve verboso. A la semana te preguntas cómo viviste sin esto.

### 8.0.2 — Instalación en el proyecto existente

```bash
# Tailwind v4 + plugin para Vite (sin tailwind.config.js)
pnpm add -D tailwindcss @tailwindcss/vite

# Utilidades para clases dinámicas seguras
pnpm add clsx tailwind-merge

# Testing: interacciones de usuario realistas
pnpm add -D @testing-library/user-event
```

**¿Por qué son críticos?**

- **@tailwindcss/vite** — integración nativa con Vite v4+, sin PostCSS manual.
- **clsx + tailwind-merge** — la función `cn()` que usan Button, Input, ProductFilters, Toast.
- **@testing-library/user-event** — simula typing, clicks, focus reales. Sin él no puedes testear formularios controlados.

**`vite.config.js`** — configuración real del proyecto:

```js
/// <reference types="vitest" />
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: "./src/test/setup.ts",
  },
  server: {
    host: true,
  },
});
```

> ⚠️ **Nota:** El bloque `test` ya está en `vite.config.js`. No necesitas un archivo `vitest.config.js` separado. La referencia `/// <reference types="vitest" />` habilita el tipado de Vitest en el IDE.

**`src/index.css`** — borra todo lo anterior y deja solo:

```css
@import "tailwindcss";

/* Tus estilos globales van DESPUÉS */
```

### 8.0.3 — package.json real del proyecto

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "test": "vitest",
    "test:coverage": "vitest run --coverage"
  },
  "dependencies": {
    "@tanstack/react-query": "^5.101.0",
    "clsx": "^2.1.1",
    "react": "^19.2.6",
    "react-dom": "^19.2.6",
    "react-router-dom": "^7.17.0",
    "tailwind-merge": "^3.3.1",
    "zustand": "^5.0.14"
  },
  "devDependencies": {
    "@eslint/js": "^10.0.1",
    "@tailwindcss/vite": "^4.3.0",
    "@testing-library/jest-dom": "^6.9.1",
    "@testing-library/react": "^16.3.2",
    "@testing-library/user-event": "^14.6.1",
    "@types/react": "^19.2.14",
    "@types/react-dom": "^19.2.3",
    "@vitejs/plugin-react": "^6.0.1",
    "@vitest/coverage-v8": "^4.1.8",
    "eslint": "^10.3.0",
    "eslint-plugin-react-hooks": "^7.1.1",
    "eslint-plugin-react-refresh": "^0.5.2",
    "globals": "^17.6.0",
    "jsdom": "^29.1.1",
    "msw": "^2.14.6",
    "tailwindcss": "^4.3.0",
    "typescript": "^6.0.3",
    "vite": "^8.0.12",
    "vitest": "^4.1.8"
  }
}
```

### 8.0.4 — Patrones clave de Tailwind que usarás en el CRUD

| Patrón           | Clases ejemplo                                        | Cuándo usarlo              |
| ---------------- | ----------------------------------------------------- | -------------------------- |
| **Responsive**   | `sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4`        | Grids adaptativos          |
| **Estado hover** | `hover:bg-blue-700 hover:shadow-md`                   | Botones interactivos       |
| **Estado focus** | `focus:outline-none focus:ring-2 focus:ring-blue-500` | Inputs accesibles          |
| **Condicional**  | `cn()` con clsx + tailwind-merge                      | Clases dinámicas seguras   |
| **Animate**      | `animate-pulse`, `animate-spin`, `animate-bounce`     | Skeletons, loaders, toasts |
| **Truncate**     | `line-clamp-2`, `truncate`                            | Títulos largos en cards    |

**Clases condicionales — el patrón correcto en JSX:**

```jsx
// ❌ Incorrecto: Tailwind no puede detectar clases construidas en runtime
const color = isError ? `bg-red` : `bg-green`; // nunca se genera "bg-red-500" completo

// ✅ Correcto: clases completas siempre presentes en el código fuente
const buttonClass = isError
  ? "bg-red-500 hover:bg-red-600"
  : "bg-green-500 hover:bg-green-600";
```

**Patrón profesional con `cn()` — usado en todo el proyecto:**

```js
// src/lib/utils.js
import { clsx } from "clsx";
import { twMerge } from "tailwind-merge";

// cn() combina clases y resuelve conflictos de Tailwind (ej: px-2 + px-4 → px-4)
export function cn(...inputs) {
  return twMerge(clsx(inputs));
}
```

```jsx
// Uso real en Button.jsx:
<button
  className={cn(
    "inline-flex items-center gap-2 rounded-lg font-medium",
    "transition-colors duration-200",
    "focus:outline-none focus:ring-2 focus:ring-offset-2",
    "disabled:opacity-50 disabled:cursor-not-allowed",
    variants[variant],
    sizes[size],
    className, // permite override desde el componente padre
  )}
>
```

### 8.0.5 — Componentes base reutilizables con Tailwind

Antes de construir el CRUD crea tu "design system" mínimo. Estos son los componentes reales del proyecto:

**`src/components/ui/Button.jsx`** — variantes + tamaños + estado loading:

```jsx
import { cn } from "../../lib/utils";

const variants = {
  primary: "bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500",
  secondary: "bg-gray-100 text-gray-700 hover:bg-gray-200 focus:ring-gray-400",
  danger: "bg-red-600 text-white hover:bg-red-700 focus:ring-red-500",
  ghost: "text-gray-600 hover:bg-gray-100 focus:ring-gray-400",
};

const sizes = {
  sm: "px-3 py-1.5 text-sm",
  md: "px-4 py-2 text-sm",
  lg: "px-6 py-3 text-base",
};

export default function Button({
  variant = "primary",
  size = "md",
  disabled = false,
  loading = false,
  className,
  children,
  ...props
}) {
  return (
    <button
      disabled={disabled || loading}
      className={cn(
        "inline-flex items-center gap-2 rounded-lg font-medium",
        "transition-colors duration-200",
        "focus:outline-none focus:ring-2 focus:ring-offset-2",
        "disabled:opacity-50 disabled:cursor-not-allowed",
        variants[variant],
        sizes[size],
        className,
      )}
      {...props}
    >
      {loading && (
        <svg className="animate-spin h-4 w-4" fill="none" viewBox="0 0 24 24">
          <circle
            className="opacity-25"
            cx="12"
            cy="12"
            r="10"
            stroke="currentColor"
            strokeWidth="4"
          />
          <path
            className="opacity-75"
            fill="currentColor"
            d="M4 12a8 8 0 018-8V0C5.37 0 0 5.37 0 12h4z"
          />
        </svg>
      )}
      {children}
    </button>
  );
}
```

**`src/components/ui/Input.jsx`** — label vinculado + manejo de error accesible:

```jsx
import { cn } from "../../lib/utils";

export default function Input({ label, error, className, id, ...props }) {
  const inputId = id || label?.toLowerCase().replace(/\s/g, "-");

  return (
    <div className="flex flex-col gap-1">
      {label && (
        <label htmlFor={inputId} className="text-sm font-medium text-gray-700">
          {label}
        </label>
      )}
      <input
        id={inputId}
        className={cn(
          "w-full rounded-lg border px-3 py-2 text-sm",
          "transition-colors duration-200",
          "focus:outline-none focus:ring-2 focus:ring-offset-1",
          error
            ? "border-red-400 focus:ring-red-400"
            : "border-gray-300 focus:ring-blue-500 focus:border-blue-500",
          className,
        )}
        {...props}
      />
      {error && <p className="text-xs text-red-500 mt-0.5">{error}</p>}
    </div>
  );
}
```

**`src/components/ui/Toast.jsx`** — notificación flotante con `animate-bounce`:

```jsx
import { cn } from "../../lib/utils";

export default function Toast({ message, type = "success" }) {
  return (
    <div className="fixed bottom-5 right-5 z-50 animate-bounce">
      <div
        className={cn(
          "px-4 py-3 rounded-lg shadow-lg border text-sm flex items-center gap-2",
          type === "success"
            ? "bg-green-50 border-green-200 text-green-800"
            : "bg-red-50 border-red-200 text-red-800",
        )}
      >
        <span>{type === "success" ? "✅" : "❌"}</span>
        <span>{message}</span>
      </div>
    </div>
  );
}
```

---

## 🔧 8.1 — Arquitectura del módulo CRUD

> **Concepto reforzado:** Separación de responsabilidades. Los componentes no hablan con la API directamente.

### 8.1.1 — Estructura de archivos real del proyecto

```
src/
├── __tests__/
│   ├── components/
│   │   ├── ProductDeleteModal.test.jsx
│   │   ├── ProductForm.test.jsx
│   │   └── ProductList.test.jsx      ← test de integración de ProductsPage
│   ├── hooks/
│   │   └── useProducts.test.js
│   └── services/
│       └── productsService.test.js
├── components/
│   ├── ui/
│   │   ├── Badge.jsx
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Modal.jsx
│   │   └── Toast.jsx
│   └── products/
│       ├── ProductCard.jsx           ← tarjeta individual con botones Editar/Eliminar
│       ├── ProductDeleteModal.jsx    ← DELETE: confirmación con alertdialog
│       ├── ProductFilters.jsx        ← filtrado por categoría con cn()
│       ├── ProductForm.jsx           ← CREATE y UPDATE: validación sin librerías
│       └── ProductList.jsx           ← READ: grid responsivo + skeleton
├── hooks/
│   └── useProducts.js               ← toda la lógica de estado + CRUD
├── lib/
│   └── utils.js                     ← cn() helper
├── mocks/
│   ├── handlers.ts                  ← handlers MSW
│   └── server.ts                    ← servidor MSW para tests
├── pages/
│   └── ProductsPage.jsx             ← orquestador: une todo
├── services/
│   └── productsService.js           ← capa de comunicación con FakeStore API
└── test/
    └── setup.ts                     ← setup global: MSW + jest-dom
```

### 8.1.2 — Por qué esta arquitectura

- **`services/`** — aísla la API. Si cambias de FakeStore a tu propio backend, solo tocas un archivo.
- **`hooks/useProducts.js`** — concentra todo el estado: loading, error, datos, operaciones CRUD. Los componentes solo reciben datos y llaman funciones.
- **`mocks/`** — MSW intercepta fetch a nivel de red, lo que hace los tests fieles a la realidad sin tocar código de producción.

---

## 🌐 8.2 — Capa de Servicios

**`src/services/productsService.js`**

```js
// Módulo ES puro — funciones, no clase. Facilita el mock en tests (vi.mock).
const BASE_URL = "https://fakestoreapi.com";

async function fetchWithError(url, options = {}) {
  const response = await fetch(url, {
    headers: { "Content-Type": "application/json" },
    ...options,
  });

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }

  return response.json();
}

// ── READ ──────────────────────────────────────────────────────────────────

export async function getAllProducts(limit) {
  const url = limit
    ? `${BASE_URL}/products?limit=${limit}`
    : `${BASE_URL}/products`;
  return fetchWithError(url);
}

export async function getProductById(id) {
  return fetchWithError(`${BASE_URL}/products/${id}`);
}

export async function getCategories() {
  return fetchWithError(`${BASE_URL}/products/categories`);
}

export async function getProductsByCategory(category) {
  return fetchWithError(
    `${BASE_URL}/products/category/${encodeURIComponent(category)}`,
  );
}

// ── CREATE ────────────────────────────────────────────────────────────────

export async function createProduct(productData) {
  return fetchWithError(`${BASE_URL}/products`, {
    method: "POST",
    body: JSON.stringify(productData),
  });
}

// ── UPDATE ────────────────────────────────────────────────────────────────

export async function updateProduct(id, productData) {
  return fetchWithError(`${BASE_URL}/products/${id}`, {
    method: "PUT",
    body: JSON.stringify(productData),
  });
}

// ── DELETE ────────────────────────────────────────────────────────────────

export async function deleteProduct(id) {
  return fetchWithError(`${BASE_URL}/products/${id}`, {
    method: "DELETE",
  });
}
```

---

## 🪝 8.3 — Custom Hook: useProducts

> **Mejoras vs. el patrón básico:** `useRef` para la categoría activa, cleanup con `cancelled` flag, y todas las operaciones CRUD usan `setState(prev => ...)` para evitar closures obsoletas.

**`src/hooks/useProducts.js`**

```js
import { useState, useEffect, useCallback, useRef } from "react";
import {
  getAllProducts,
  createProduct,
  updateProduct,
  deleteProduct,
  getCategories,
  getProductsByCategory,
} from "../services/productsService";

const initialState = {
  products: [],
  categories: [],
  loading: false,
  error: null,
  selectedCategory: "all",
};

export function useProducts() {
  const [state, setState] = useState(initialState);

  // ✅ Ref para rastrear la categoría activa sin causar re-renders
  const categoryRef = useRef("all");

  useEffect(() => {
    let cancelled = false; // ✅ evita setState si el componente se desmontó

    async function load() {
      setState((prev) => ({ ...prev, loading: true, error: null }));

      try {
        const category = categoryRef.current;
        const [products, categories] = await Promise.all([
          category === "all"
            ? getAllProducts()
            : getProductsByCategory(category),
          getCategories(),
        ]);

        if (!cancelled) {
          setState((prev) => ({
            ...prev,
            products,
            categories,
            loading: false,
            selectedCategory: category,
          }));
        }
      } catch (err) {
        if (!cancelled) {
          setState((prev) => ({
            ...prev,
            loading: false,
            error: err.message || "Error al cargar productos",
          }));
        }
      }
    }

    load();

    return () => {
      cancelled = true; // cleanup al desmontar
    };
  }, []); // array vacío = solo corre al montar

  // ── filterByCategory ─────────────────────────────────────────────────

  const filterByCategory = useCallback(async (category) => {
    categoryRef.current = category;
    setState((prev) => ({
      ...prev,
      loading: true,
      error: null,
      selectedCategory: category,
    }));

    try {
      const products = await (category === "all"
        ? getAllProducts()
        : getProductsByCategory(category));
      setState((prev) => ({ ...prev, products, loading: false }));
    } catch (err) {
      setState((prev) => ({ ...prev, loading: false, error: err.message }));
    }
  }, []);

  // ── CRUD Operations ───────────────────────────────────────────────────
  // ✅ Todas usan setState(prev => ...) — nunca leen state directamente
  //    Esto evita closures obsoletas y elimina la necesidad de [state] en deps

  const addProduct = useCallback(async (productData) => {
    setState((prev) => ({ ...prev, loading: true, error: null }));
    try {
      const newProduct = await createProduct(productData);
      setState((prev) => ({
        ...prev,
        products: [{ ...productData, id: newProduct.id }, ...prev.products],
        loading: false,
      }));
      return { success: true, data: newProduct };
    } catch (err) {
      setState((prev) => ({ ...prev, loading: false, error: err.message }));
      return { success: false, error: err.message };
    }
  }, []);

  const editProduct = useCallback(async (id, productData) => {
    setState((prev) => ({ ...prev, loading: true, error: null }));
    try {
      const updated = await updateProduct(id, productData);
      setState((prev) => ({
        ...prev,
        products: prev.products.map((p) =>
          p.id === id ? { ...p, ...productData } : p,
        ),
        loading: false,
      }));
      return { success: true, data: updated };
    } catch (err) {
      setState((prev) => ({ ...prev, loading: false, error: err.message }));
      return { success: false, error: err.message };
    }
  }, []);

  const removeProduct = useCallback(async (id) => {
    setState((prev) => ({ ...prev, loading: true, error: null }));
    try {
      await deleteProduct(id);
      setState((prev) => ({
        ...prev,
        products: prev.products.filter((p) => p.id !== id),
        loading: false,
      }));
      return { success: true };
    } catch (err) {
      setState((prev) => ({ ...prev, loading: false, error: err.message }));
      return { success: false, error: err.message };
    }
  }, []);

  return {
    ...state,
    addProduct,
    editProduct,
    removeProduct,
    filterByCategory,
    refetch: () => filterByCategory(categoryRef.current),
  };
}
```

**¿Por qué `useRef` para la categoría?**

Si guardáramos `selectedCategory` como estado y lo leyéramos dentro del efecto, necesitaríamos agregarlo al array de dependencias, lo que haría que el efecto se re-ejecute cada vez que cambia — produciendo loops o fetches dobles. El ref no causa re-renders y persiste entre renders sin ser una dependencia del efecto.

**¿Por qué `setState(prev => ...)` en lugar de leer `state.products`?**

Los callbacks de `useCallback` con `[]` capturan el state en el momento de creación. Si actualizas con `setState({ ...state, products: [...] })`, estarías usando el estado viejo (closure obsoleta). Con `setState(prev => ...)` siempre tienes el valor más reciente, sin necesidad de agregar `state` a las dependencias.

---

## 🖥️ 8.4 — Componentes de UI

### 8.4.1 — ProductsPage (orquestador)

**`src/pages/ProductsPage.jsx`**

```jsx
import { useState } from "react";
import { useProducts } from "../hooks/useProducts";
import ProductList from "../components/products/ProductList";
import ProductForm from "../components/products/ProductForm";
import ProductDeleteModal from "../components/products/ProductDeleteModal";
import ProductFilters from "../components/products/ProductFilters";
import Button from "../components/ui/Button";
import Toast from "../components/ui/Toast";

export default function ProductsPage() {
  const {
    products,
    categories,
    loading,
    error,
    selectedCategory,
    addProduct,
    editProduct,
    removeProduct,
    filterByCategory,
  } = useProducts();

  const [modal, setModal] = useState({ type: null, product: null });
  const [toast, setToast] = useState(null);

  const showToast = (message, type = "success") => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 3500);
  };

  const closeModal = () => setModal({ type: null, product: null });

  const handleCreate = async (data) => {
    const result = await addProduct(data);
    if (result.success) {
      showToast("Producto creado correctamente");
      closeModal();
    } else {
      showToast(result.error, "error");
    }
  };

  const handleEdit = async (data) => {
    const result = await editProduct(modal.product.id, data);
    if (result.success) {
      showToast("Producto actualizado");
      closeModal();
    } else {
      showToast(result.error, "error");
    }
  };

  const handleDelete = async () => {
    const result = await removeProduct(modal.product.id);
    if (result.success) {
      showToast("Producto eliminado");
      closeModal();
    } else {
      showToast(result.error, "error");
    }
  };

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Header */}
      <div className="bg-white border-b border-gray-200 px-6 py-4">
        <div className="max-w-7xl mx-auto flex items-center justify-between">
          <div>
            <h1 className="text-2xl font-bold text-gray-900">
              Gestión de Productos
            </h1>
            <p className="text-sm text-gray-500 mt-0.5">
              {products.length} productos · FakeStore API
            </p>
          </div>
          <Button onClick={() => setModal({ type: "create", product: null })}>
            + Nuevo Producto
          </Button>
        </div>
      </div>

      {/* Contenido */}
      <div className="max-w-7xl mx-auto px-6 py-6">
        {error && (
          <div className="mb-4 p-4 bg-red-50 border border-red-200 rounded-lg text-red-700 text-sm">
            ⚠️ {error}
          </div>
        )}

        <ProductFilters
          categories={categories}
          selected={selectedCategory}
          onSelect={filterByCategory}
        />

        <ProductList
          products={products}
          loading={loading}
          onEdit={(product) => setModal({ type: "edit", product })}
          onDelete={(product) => setModal({ type: "delete", product })}
        />
      </div>

      {(modal.type === "create" || modal.type === "edit") && (
        <ProductForm
          product={modal.product}
          onSubmit={modal.type === "create" ? handleCreate : handleEdit}
          onClose={closeModal}
          loading={loading}
        />
      )}

      {modal.type === "delete" && (
        <ProductDeleteModal
          product={modal.product}
          onConfirm={handleDelete}
          onClose={closeModal}
          loading={loading}
        />
      )}

      {toast && <Toast message={toast.message} type={toast.type} />}
    </div>
  );
}
```

### 8.4.2 — ProductList (READ) + skeleton

**`src/components/products/ProductList.jsx`**

```jsx
import ProductCard from "./ProductCard";

function ProductSkeleton() {
  return (
    <div className="bg-white rounded-xl border border-gray-100 overflow-hidden animate-pulse">
      <div className="h-48 bg-gray-200" />
      <div className="p-4 space-y-2">
        <div className="h-4 bg-gray-200 rounded w-3/4" />
        <div className="h-3 bg-gray-200 rounded w-1/2" />
        <div className="h-4 bg-gray-200 rounded w-1/4 mt-3" />
      </div>
    </div>
  );
}

export default function ProductList({ products, loading, onEdit, onDelete }) {
  if (loading) {
    return (
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4 mt-4">
        {Array.from({ length: 8 }).map((_, i) => (
          <ProductSkeleton key={i} />
        ))}
      </div>
    );
  }

  if (products.length === 0) {
    return (
      <div className="text-center py-16">
        <p className="text-4xl mb-2">📦</p>
        <p className="text-gray-500 text-sm">
          No hay productos en esta categoría
        </p>
      </div>
    );
  }

  return (
    <div
      role="list"
      aria-label="Lista de productos"
      className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4 mt-4"
    >
      {products.map((product) => (
        <ProductCard
          key={product.id}
          product={product}
          onEdit={onEdit}
          onDelete={onDelete}
        />
      ))}
    </div>
  );
}
```

### 8.4.3 — ProductCard

**`src/components/products/ProductCard.jsx`**

```jsx
import Button from "../ui/Button";

export default function ProductCard({ product, onEdit, onDelete }) {
  return (
    <div className="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition-shadow duration-200 flex flex-col">
      <div className="h-48 bg-gray-50 flex items-center justify-center p-4 relative">
        <img
          src={product.image || "https://placehold.co/200x200?text=No+Image"}
          alt={product.title}
          className="max-h-full max-w-full object-contain"
        />
        <span className="absolute top-3 right-3 bg-blue-100 text-blue-800 text-xs font-semibold px-2 py-1 rounded-full uppercase">
          {product.category}
        </span>
      </div>

      <div className="p-4 flex flex-col flex-1">
        <h3
          className="font-semibold text-gray-900 line-clamp-2 min-h-[3rem] text-sm hover:text-blue-600 transition-colors"
          title={product.title}
        >
          {product.title}
        </h3>

        <p className="text-gray-500 text-xs mt-1 line-clamp-3 flex-1">
          {product.description}
        </p>

        <div className="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between">
          <span className="text-lg font-bold text-gray-900">
            ${product.price?.toFixed(2)}
          </span>

          <div className="flex gap-1">
            <Button variant="ghost" size="sm" onClick={() => onEdit(product)}>
              Editar
            </Button>
            <Button variant="danger" size="sm" onClick={() => onDelete(product)}>
              Eliminar
            </Button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

### 8.4.4 — ProductFilters

**`src/components/products/ProductFilters.jsx`**

```jsx
import { cn } from "../../lib/utils";

export default function ProductFilters({ categories, selected, onSelect }) {
  return (
    <div className="flex flex-wrap gap-2 mb-6 items-center">
      <span className="text-sm font-medium text-gray-500 mr-2">
        Categorías:
      </span>
      <button
        onClick={() => onSelect("all")}
        className={cn(
          "px-4 py-1.5 rounded-full text-xs font-semibold transition-all duration-200 uppercase",
          selected === "all"
            ? "bg-blue-600 text-white shadow-sm"
            : "bg-white border border-gray-200 text-gray-700 hover:bg-gray-50",
        )}
      >
        Todas
      </button>
      {categories.map((category) => (
        <button
          key={category}
          onClick={() => onSelect(category)}
          className={cn(
            "px-4 py-1.5 rounded-full text-xs font-semibold transition-all duration-200 uppercase",
            selected === category
              ? "bg-blue-600 text-white shadow-sm"
              : "bg-white border border-gray-200 text-gray-700 hover:bg-gray-50",
          )}
        >
          {category}
        </button>
      ))}
    </div>
  );
}
```

### 8.4.5 — ProductForm (CREATE + UPDATE)

> **Mejora clave vs. el patrón básico:** inicialización con función lazy `useState(() => buildInitialValues(product))` en lugar de `useEffect` + `setValues`. Esto elimina un render extra y evita parpadeos del formulario al abrir el modal de edición.

**`src/components/products/ProductForm.jsx`**

```jsx
import { useState } from "react";
import Button from "../ui/Button";
import Input from "../ui/Input";

function validate(values) {
  const errors = {};
  if (!values.title?.trim()) errors.title = "El título es requerido";
  if (!values.price || isNaN(values.price) || Number(values.price) <= 0)
    errors.price = "Precio debe ser mayor a 0";
  if (!values.category?.trim()) errors.category = "La categoría es requerida";
  if (!values.description?.trim())
    errors.description = "La descripción es requerida";
  return errors;
}

// ✅ Función pura que construye el estado inicial desde las props
function buildInitialValues(product) {
  if (!product)
    return { title: "", price: "", category: "", description: "", image: "" };
  return {
    title: product.title || "",
    price: product.price?.toString() || "",
    category: product.category || "",
    description: product.description || "",
    image: product.image || "",
  };
}

export default function ProductForm({ product, onSubmit, onClose, loading }) {
  // ✅ Inicialización lazy: se ejecuta una vez, con los datos correctos desde el inicio
  const [values, setValues] = useState(() => buildInitialValues(product));
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const isEditing = Boolean(product);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues((prev) => ({ ...prev, [name]: value }));
    if (errors[name]) setErrors((prev) => ({ ...prev, [name]: undefined }));
  };

  const handleBlur = (e) => {
    setTouched((prev) => ({ ...prev, [e.target.name]: true }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const newErrors = validate(values);
    if (Object.keys(newErrors).length > 0) {
      setErrors(newErrors);
      setTouched({ title: true, price: true, category: true, description: true });
      return;
    }
    onSubmit({ ...values, price: Number(values.price) });
  };

  return (
    <div
      className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4"
      role="dialog"
      aria-modal="true"
      aria-labelledby="form-title"
    >
      <div className="bg-white rounded-2xl shadow-xl w-full max-w-lg max-h-[90vh] overflow-y-auto">
        <div className="flex items-center justify-between p-6 border-b border-gray-100">
          <h2 id="form-title" className="text-lg font-semibold text-gray-900">
            {isEditing ? "Editar Producto" : "Nuevo Producto"}
          </h2>
          <button
            onClick={onClose}
            aria-label="Cerrar"
            className="text-gray-400 hover:text-gray-600 transition-colors rounded-lg p-1"
          >
            ✕
          </button>
        </div>

        <form onSubmit={handleSubmit} noValidate className="p-6 space-y-4">
          <Input
            label="Título del producto"
            name="title"
            value={values.title}
            onChange={handleChange}
            onBlur={handleBlur}
            error={touched.title && errors.title}
            placeholder="Ej. Laptop gamer ultrabook"
          />

          <div className="grid grid-cols-2 gap-4">
            <Input
              label="Precio (USD)"
              name="price"
              type="number"
              min="0"
              step="0.01"
              value={values.price}
              onChange={handleChange}
              onBlur={handleBlur}
              error={touched.price && errors.price}
              placeholder="0.00"
            />
            <Input
              label="Categoría"
              name="category"
              value={values.category}
              onChange={handleChange}
              onBlur={handleBlur}
              error={touched.category && errors.category}
              placeholder="Ej. electronics"
            />
          </div>

          <div className="flex flex-col gap-1">
            {/* ✅ label con htmlFor explícito para que RTL pueda usar getByLabelText */}
            <label
              htmlFor="description-input"
              className="text-sm font-medium text-gray-700"
            >
              Descripción
            </label>
            <textarea
              id="description-input"
              name="description"
              rows={3}
              value={values.description}
              onChange={handleChange}
              onBlur={handleBlur}
              placeholder="Descripción del producto..."
              className={`w-full rounded-lg border px-3 py-2 text-sm resize-none
                focus:outline-none focus:ring-2 focus:ring-offset-1
                ${
                  touched.description && errors.description
                    ? "border-red-400 focus:ring-red-400"
                    : "border-gray-300 focus:ring-blue-500"
                }`}
            />
            {touched.description && errors.description && (
              <p className="text-xs text-red-500">{errors.description}</p>
            )}
          </div>

          <Input
            label="URL de imagen (opcional)"
            name="image"
            type="url"
            value={values.image}
            onChange={handleChange}
            placeholder="https://..."
          />

          <div className="flex gap-3 pt-2">
            <Button
              type="button"
              variant="secondary"
              onClick={onClose}
              className="flex-1"
            >
              Cancelar
            </Button>
            <Button type="submit" loading={loading} className="flex-1">
              {isEditing ? "Guardar cambios" : "Crear producto"}
            </Button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

### 8.4.6 — ProductDeleteModal (DELETE)

**`src/components/products/ProductDeleteModal.jsx`**

```jsx
import Button from "../ui/Button";

export default function ProductDeleteModal({
  product,
  onConfirm,
  onClose,
  loading,
}) {
  return (
    <div
      className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4"
      role="alertdialog"
      aria-modal="true"
      aria-labelledby="delete-title"
    >
      <div className="bg-white rounded-2xl shadow-xl w-full max-w-sm p-6">
        <div className="text-center mb-4">
          <div className="text-4xl mb-3">🗑️</div>
          <h2 id="delete-title" className="text-lg font-semibold text-gray-900">
            ¿Eliminar producto?
          </h2>
          <p className="text-sm text-gray-500 mt-2">
            <strong className="text-gray-700">"{product?.title}"</strong> será
            eliminado permanentemente. Esta acción no se puede deshacer.
          </p>
        </div>

        <div className="flex gap-3">
          <Button variant="secondary" onClick={onClose} className="flex-1">
            Cancelar
          </Button>
          <Button
            variant="danger"
            loading={loading}
            onClick={onConfirm}
            className="flex-1"
          >
            Sí, eliminar
          </Button>
        </div>
      </div>
    </div>
  );
}
```

> **`role="alertdialog"` vs `role="dialog"`:** Usa `alertdialog` cuando el modal requiere una respuesta inmediata del usuario (como confirmar una eliminación destructiva). Para formularios normales usa `dialog`.

---

## 🧪 8.5 — Testing

### 8.5.1 — Setup real del proyecto

El proyecto usa **MSW** como capa de intercepción de red y **Vitest** como runner. El setup está en `src/test/setup.ts`:

```ts
// src/test/setup.ts
import { afterEach, beforeAll, afterAll } from "vitest";
import { cleanup } from "@testing-library/react";
import "@testing-library/jest-dom/vitest";
import { server } from "../mocks/server";

beforeAll(() => server.listen());
afterEach(() => {
  server.resetHandlers(); // evita que handlers de un test afecten a otros
  cleanup();
});
afterAll(() => server.close());
```

**`src/mocks/server.ts`:**

```ts
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

**`src/mocks/handlers.ts`** — aquí defines los endpoints que quieres interceptar globalmente:

```ts
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/usuario", () => {
    return HttpResponse.json({
      id: 1,
      nombre: "Usuario de Prueba",
      email: "test@ejemplo.com",
    });
  }),
];
```

> **Estrategia de mocking:** Para los tests de `productsService` se usa `vi.stubGlobal("fetch", mockFetch)` y se cierra MSW en ese archivo (`server.close()`), ya que testear la capa de servicios implica verificar exactamente qué se le pasa a `fetch`. Para el hook y los componentes se mockea el módulo completo con `vi.mock()`.

### 8.5.2 — Test de la capa de servicios

**`src/__tests__/services/productsService.test.js`**

```js
import { describe, it, expect, vi, beforeEach, beforeAll } from "vitest";
import {
  getAllProducts,
  getProductById,
  createProduct,
  updateProduct,
  deleteProduct,
  getCategories,
} from "../../services/productsService";
import { server } from "../../mocks/server";

const mockFetch = vi.fn();
vi.stubGlobal("fetch", mockFetch);

// MSW interferiría con el mock de fetch — lo cerramos en este archivo
beforeAll(() => server.close());

function mockResponse(data, ok = true, status = 200) {
  return Promise.resolve({
    ok,
    status,
    statusText: ok ? "OK" : "Not Found",
    json: () => Promise.resolve(data),
  });
}

describe("productsService", () => {
  beforeEach(() => mockFetch.mockClear());

  describe("getAllProducts()", () => {
    it("devuelve lista de productos correctamente", async () => {
      const fakeProducts = [{ id: 1, title: "Test" }];
      mockFetch.mockReturnValue(mockResponse(fakeProducts));

      const result = await getAllProducts();

      expect(mockFetch).toHaveBeenCalledWith(
        "https://fakestoreapi.com/products",
        expect.objectContaining({ headers: expect.any(Object) }),
      );
      expect(result).toEqual(fakeProducts);
    });

    it("agrega ?limit= cuando se pasa el parámetro", async () => {
      mockFetch.mockReturnValue(mockResponse([]));
      await getAllProducts(5);
      expect(mockFetch).toHaveBeenCalledWith(
        "https://fakestoreapi.com/products?limit=5",
        expect.any(Object),
      );
    });

    it("lanza Error cuando el servidor responde con error HTTP", async () => {
      mockFetch.mockReturnValue(mockResponse(null, false, 500));
      await expect(getAllProducts()).rejects.toThrow("HTTP 500");
    });
  });

  describe("getProductById()", () => {
    it("llama al endpoint correcto con el id", async () => {
      mockFetch.mockReturnValue(mockResponse({ id: 7 }));
      const result = await getProductById(7);
      expect(mockFetch).toHaveBeenCalledWith(
        "https://fakestoreapi.com/products/7",
        expect.any(Object),
      );
      expect(result.id).toBe(7);
    });

    it("lanza Error cuando el producto no existe (404)", async () => {
      mockFetch.mockReturnValue(mockResponse(null, false, 404));
      await expect(getProductById(999)).rejects.toThrow("HTTP 404");
    });
  });

  describe("createProduct()", () => {
    it("envía POST con el body correcto", async () => {
      const newProduct = { title: "Nuevo", price: 10, category: "test" };
      mockFetch.mockReturnValue(mockResponse({ id: 21, ...newProduct }));

      const result = await createProduct(newProduct);

      expect(mockFetch).toHaveBeenCalledWith(
        "https://fakestoreapi.com/products",
        expect.objectContaining({
          method: "POST",
          body: JSON.stringify(newProduct),
        }),
      );
      expect(result.id).toBe(21);
    });
  });

  describe("updateProduct()", () => {
    it("envía PUT al endpoint del producto con los datos", async () => {
      const updates = { title: "Editado", price: 99 };
      mockFetch.mockReturnValue(mockResponse({ id: 3, ...updates }));

      await updateProduct(3, updates);

      expect(mockFetch).toHaveBeenCalledWith(
        "https://fakestoreapi.com/products/3",
        expect.objectContaining({
          method: "PUT",
          body: JSON.stringify(updates),
        }),
      );
    });
  });

  describe("deleteProduct()", () => {
    it("envía DELETE al endpoint correcto", async () => {
      mockFetch.mockReturnValue(mockResponse({ id: 5 }));
      await deleteProduct(5);
      expect(mockFetch).toHaveBeenCalledWith(
        "https://fakestoreapi.com/products/5",
        expect.objectContaining({ method: "DELETE" }),
      );
    });

    it("lanza Error si el DELETE falla", async () => {
      mockFetch.mockReturnValue(mockResponse(null, false, 403));
      await expect(deleteProduct(1)).rejects.toThrow("HTTP 403");
    });
  });

  describe("getCategories()", () => {
    it("devuelve array de categorías", async () => {
      const cats = ["electronics", "jewelery"];
      mockFetch.mockReturnValue(mockResponse(cats));
      const result = await getCategories();
      expect(result).toEqual(cats);
    });
  });
});
```

### 8.5.3 — Test del Custom Hook

> **Nota importante:** El hook real usa `useRef` y `useEffect` con `cancelled` flag. Los tests siguen funcionando igual porque `vi.mock()` mockea el módulo entero y `act(async () => {})` espera a que todos los efectos y actualizaciones de estado se resuelvan.

**`src/__tests__/hooks/useProducts.test.js`**

```js
import { describe, it, expect, vi, beforeEach } from "vitest";
import { renderHook, act } from "@testing-library/react";
import { useProducts } from "../../hooks/useProducts";
import * as service from "../../services/productsService";

vi.mock("../../services/productsService");

const fakeProducts = [
  { id: 1, title: "Producto A", price: 10, category: "electronics", description: "desc", image: "" },
  { id: 2, title: "Producto B", price: 20, category: "jewelery", description: "desc", image: "" },
];
const fakeCategories = ["electronics", "jewelery"];

describe("useProducts", () => {
  beforeEach(() => {
    vi.resetAllMocks();
    service.getAllProducts.mockResolvedValue(fakeProducts);
    service.getCategories.mockResolvedValue(fakeCategories);
    service.getProductsByCategory.mockResolvedValue([fakeProducts[0]]);
    service.createProduct.mockResolvedValue({ id: 99, title: "Nuevo" });
    service.updateProduct.mockResolvedValue({ id: 1, title: "Editado" });
    service.deleteProduct.mockResolvedValue({ id: 1 });
  });

  it("carga productos y categorías al montar", async () => {
    const { result } = renderHook(() => useProducts());
    expect(result.current.loading).toBe(true);

    await act(async () => {});

    expect(result.current.products).toEqual(fakeProducts);
    expect(result.current.categories).toEqual(fakeCategories);
    expect(result.current.loading).toBe(false);
    expect(result.current.error).toBeNull();
  });

  it("maneja error en la carga inicial", async () => {
    service.getAllProducts.mockRejectedValue(new Error("Network error"));
    const { result } = renderHook(() => useProducts());

    await act(async () => {});

    expect(result.current.error).toBe("Network error");
    expect(result.current.products).toEqual([]);
  });

  it("addProduct agrega el nuevo producto al estado", async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {});

    const newProductData = { title: "Nuevo", price: 50, category: "test", description: "x", image: "" };

    await act(async () => {
      const res = await result.current.addProduct(newProductData);
      expect(res.success).toBe(true);
    });

    expect(result.current.products.some((p) => p.title === "Nuevo")).toBe(true);
  });

  it("editProduct actualiza el producto en el estado local", async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {});

    await act(async () => {
      await result.current.editProduct(1, {
        title: "Editado",
        price: 99,
        category: "electronics",
        description: "x",
        image: "",
      });
    });

    expect(result.current.products.find((p) => p.id === 1).title).toBe("Editado");
  });

  it("removeProduct elimina el producto del estado local", async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {});

    await act(async () => {
      const res = await result.current.removeProduct(1);
      expect(res.success).toBe(true);
    });

    expect(result.current.products.find((p) => p.id === 1)).toBeUndefined();
  });

  it("filterByCategory filtra correctamente por categoría", async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {});

    await act(async () => {
      result.current.filterByCategory("electronics");
    });
    await act(async () => {});

    expect(service.getProductsByCategory).toHaveBeenCalledWith("electronics");
    expect(result.current.selectedCategory).toBe("electronics");
  });
});
```

### 8.5.4 — Test del componente ProductForm

**`src/__tests__/components/ProductForm.test.jsx`**

```jsx
import { describe, it, expect, vi, beforeEach } from "vitest";
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import ProductForm from "../../components/products/ProductForm";

const mockOnSubmit = vi.fn();
const mockOnClose = vi.fn();

const defaultProps = {
  product: null,
  onSubmit: mockOnSubmit,
  onClose: mockOnClose,
  loading: false,
};

describe("ProductForm", () => {
  beforeEach(() => {
    mockOnSubmit.mockClear();
    mockOnClose.mockClear();
  });

  it("renderiza el formulario de creación correctamente", () => {
    render(<ProductForm {...defaultProps} />);
    expect(screen.getByRole("dialog")).toBeInTheDocument();
    expect(screen.getByText("Nuevo Producto")).toBeInTheDocument();
    expect(screen.getByLabelText(/título/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/precio/i)).toBeInTheDocument();
  });

  it("pre-popula los campos cuando se edita un producto", () => {
    const product = {
      id: 1,
      title: "Laptop",
      price: 999,
      category: "electronics",
      description: "Buena laptop",
      image: "",
    };
    render(<ProductForm {...defaultProps} product={product} />);
    expect(screen.getByDisplayValue("Laptop")).toBeInTheDocument();
    expect(screen.getByDisplayValue("999")).toBeInTheDocument();
  });

  it("muestra errores de validación cuando el formulario está incompleto", async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);

    await user.click(screen.getByRole("button", { name: /crear producto/i }));

    await waitFor(() => {
      expect(screen.getByText(/título es requerido/i)).toBeInTheDocument();
      expect(screen.getByText(/precio debe ser mayor/i)).toBeInTheDocument();
    });

    expect(mockOnSubmit).not.toHaveBeenCalled();
  });

  it("llama a onSubmit con los datos correctos al completar el formulario", async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);

    await user.type(screen.getByLabelText(/título/i), "Nuevo Producto Test");
    await user.type(screen.getByLabelText(/precio/i), "49.99");
    await user.type(screen.getByLabelText(/categoría/i), "electronics");
    await user.type(screen.getByLabelText(/descripción/i), "Descripción de prueba");

    await user.click(screen.getByRole("button", { name: /crear producto/i }));

    await waitFor(() => {
      expect(mockOnSubmit).toHaveBeenCalledWith(
        expect.objectContaining({
          title: "Nuevo Producto Test",
          price: 49.99,
          category: "electronics",
          description: "Descripción de prueba",
        }),
      );
    });
  });

  it("llama a onClose al presionar Cancelar", async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);
    await user.click(screen.getByRole("button", { name: /cancelar/i }));
    expect(mockOnClose).toHaveBeenCalledOnce();
  });

  it("deshabilita el botón de submit cuando loading=true", () => {
    render(<ProductForm {...defaultProps} loading={true} />);
    expect(
      screen.getByRole("button", { name: /crear producto/i }),
    ).toBeDisabled();
  });

  it("no envía precios negativos o cero", async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);

    await user.type(screen.getByLabelText(/precio/i), "-5");
    await user.click(screen.getByRole("button", { name: /crear producto/i }));

    await waitFor(() => {
      expect(screen.getByText(/precio debe ser mayor/i)).toBeInTheDocument();
    });
    expect(mockOnSubmit).not.toHaveBeenCalled();
  });
});
```

### 8.5.5 — Test de ProductDeleteModal

**`src/__tests__/components/ProductDeleteModal.test.jsx`**

```jsx
import { describe, it, expect, vi, beforeEach } from "vitest";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import ProductDeleteModal from "../../components/products/ProductDeleteModal";

const mockProduct = { id: 1, title: "Producto de Prueba" };
const mockOnConfirm = vi.fn();
const mockOnClose = vi.fn();

describe("ProductDeleteModal", () => {
  beforeEach(() => {
    mockOnConfirm.mockClear();
    mockOnClose.mockClear();
  });

  it("muestra el nombre del producto a eliminar", () => {
    render(
      <ProductDeleteModal
        product={mockProduct}
        onConfirm={mockOnConfirm}
        onClose={mockOnClose}
        loading={false}
      />,
    );
    expect(screen.getByText(/Producto de Prueba/i)).toBeInTheDocument();
    expect(screen.getByRole("alertdialog")).toBeInTheDocument();
  });

  it('llama a onConfirm al hacer clic en "Sí, eliminar"', async () => {
    const user = userEvent.setup();
    render(
      <ProductDeleteModal
        product={mockProduct}
        onConfirm={mockOnConfirm}
        onClose={mockOnClose}
        loading={false}
      />,
    );
    await user.click(screen.getByRole("button", { name: /sí, eliminar/i }));
    expect(mockOnConfirm).toHaveBeenCalledOnce();
  });

  it('llama a onClose al hacer clic en "Cancelar"', async () => {
    const user = userEvent.setup();
    render(
      <ProductDeleteModal
        product={mockProduct}
        onConfirm={mockOnConfirm}
        onClose={mockOnClose}
        loading={false}
      />,
    );
    await user.click(screen.getByRole("button", { name: /cancelar/i }));
    expect(mockOnClose).toHaveBeenCalledOnce();
  });

  it("deshabilita el botón de confirmación cuando loading=true", () => {
    render(
      <ProductDeleteModal
        product={mockProduct}
        onConfirm={mockOnConfirm}
        onClose={mockOnClose}
        loading={true}
      />,
    );
    expect(
      screen.getByRole("button", { name: /sí, eliminar/i }),
    ).toBeDisabled();
  });
});
```

### 8.5.6 — Test de integración: ProductsPage

> Este archivo está en `src/__tests__/components/ProductList.test.jsx` pero en realidad testea `ProductsPage` completa — es un test de integración que verifica el flujo UI→hook→servicio.

**`src/__tests__/components/ProductList.test.jsx`**

```jsx
import { describe, it, expect, vi, beforeEach } from "vitest";
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import ProductsPage from "../../pages/ProductsPage";
import * as service from "../../services/productsService";

vi.mock("../../services/productsService");

const fakeProducts = [
  {
    id: 1,
    title: "Laptop Gaming",
    price: 999,
    category: "electronics",
    description: "Desc",
    image: "",
    rating: { rate: 4.5, count: 10 },
  },
];

describe("ProductsPage — integración", () => {
  beforeEach(() => {
    vi.resetAllMocks();
    service.getAllProducts.mockResolvedValue(fakeProducts);
    service.getCategories.mockResolvedValue(["electronics"]);
    service.createProduct.mockResolvedValue({ id: 21, title: "Nuevo" });
    service.updateProduct.mockResolvedValue({ id: 1 });
    service.deleteProduct.mockResolvedValue({ id: 1 });
  });

  it("muestra los productos tras la carga", async () => {
    render(<ProductsPage />);
    await waitFor(() => {
      expect(screen.getByText("Laptop Gaming")).toBeInTheDocument();
    });
  });

  it('abre el modal de creación al hacer clic en "+ Nuevo Producto"', async () => {
    const user = userEvent.setup();
    render(<ProductsPage />);
    await waitFor(() => screen.getByText("Laptop Gaming"));

    await user.click(screen.getByRole("button", { name: /nuevo producto/i }));
    expect(screen.getByRole("dialog")).toBeInTheDocument();
    expect(screen.getByText("Nuevo Producto")).toBeInTheDocument();
  });

  it("muestra error banner cuando la carga falla", async () => {
    service.getAllProducts.mockRejectedValue(new Error("Network error"));
    render(<ProductsPage />);
    await waitFor(() => {
      expect(screen.getByText(/network error/i)).toBeInTheDocument();
    });
  });
});
```

---

## ✅ 8.6 — Checklist de la fase

- [ ] Tailwind v4 instalado y funcionando via `@tailwindcss/vite`
- [ ] `cn()` en `src/lib/utils.js` disponible para todos los componentes
- [ ] Componentes UI base: `Button`, `Input`, `Toast`
- [ ] Capa de servicios en `src/services/productsService.js`
- [ ] Hook `useProducts` con cleanup flag y `setState(prev => ...)`
- [ ] CRUD completo: ProductsPage, ProductList, ProductCard, ProductForm, ProductDeleteModal, ProductFilters
- [ ] Setup de testing: Vitest + RTL + MSW en `src/test/setup.ts`
- [ ] Tests de servicios con `vi.stubGlobal("fetch", mockFetch)` + `server.close()`
- [ ] Tests del hook con `vi.mock()` + `renderHook` + `act`
- [ ] Tests de componentes con `userEvent` (formularios, modales)
- [ ] Test de integración de `ProductsPage`
- [ ] `pnpm test` pasa sin errores
