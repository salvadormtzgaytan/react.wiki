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
- El CSS final es pequeño porque solo incluye lo que usas (PurgeCSS automático).
- La consistencia visual viene del sistema de diseño integrado (espaciado, colores, tipografía).
- Colocación: el estilo vive junto al markup, no en un archivo separado.

**La curva de aprendizaje:** Los primeros días el JSX se ve verboso. A la semana te preguntas cómo viviste sin esto.

### 8.0.2 — Instalación en el proyecto existente

```bash
# Instalar Tailwind v4 (la versión moderna sin archivo de configuración extenso)
pnpm add -D tailwindcss @tailwindcss/vite
pnpm add clsx tailwind-merge
pnpm add -D @testing-library/user-event
```
**¿Por qué son críticos?**

* **@testing-library/user-event** — simula interacciones reales del usuario (typing, clicks, focus). Sin él no puedes testear formularios, todos los tests del temario lo usan.
* **clsx + tailwind-merge** — la función cn() que usamos en Button.jsx, Input.jsx y todos los componentes de UI los necesita.

**Para Tailwind v4, configura `vite.config.js`:**
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'   // 👈 agrega esto

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),   // 👈 y esto
  ],
})
```
**En `src/index.css`:**  borra todo lo que haya y pon solo esto:
```css
@import "tailwindcss";

/* Tus estilos globales van DESPUÉS */
```
### El package.json final correcto sería:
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

### 8.0.3 — Patrones clave de Tailwind que usarás en el CRUD

| Patrón | Clases | Cuándo |
|--------|--------|--------|
| **Responsive** | `sm:grid-cols-2 lg:grid-cols-4` | Grids adaptativos |
| **Estado hover** | `hover:bg-blue-700 hover:shadow-lg` | Botones interactivos |
| **Estado focus** | `focus:outline-none focus:ring-2 focus:ring-blue-500` | Inputs accesibles |
| **Condicional** | Template literals en JSX | Clases dinámicas |
| **Dark mode** | `dark:bg-gray-800 dark:text-white` | Tema oscuro |
| **Group hover** | `group hover:[child]:opacity-100` | Hover en padre afecta hijo |

**Clases condicionales — el patrón correcto en JSX:**
```jsx
// ❌ Incorrecto: Tailwind no puede purgar clases construidas dinámicamente
const color = isError ? `bg-red` : `bg-green`;  // "bg-red-500" nunca se construye completo

// ✅ Correcto: clases completas siempre visibles para el compilador
const buttonClass = isError 
  ? 'bg-red-500 hover:bg-red-600' 
  : 'bg-green-500 hover:bg-green-600';
```

**Librería `clsx` + `tailwind-merge` (patrón profesional):**
```bash
pnpm add clsx tailwind-merge
```
```js
// src/lib/utils.js
import { clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

// cn() = combina clases y resuelve conflictos de Tailwind
export function cn(...inputs) {
  return twMerge(clsx(inputs));
}
```
```jsx
// Uso:
<button className={cn(
  'px-4 py-2 rounded-lg font-medium transition-colors',
  isPrimary && 'bg-blue-600 text-white hover:bg-blue-700',
  isDestructive && 'bg-red-600 text-white hover:bg-red-700',
  disabled && 'opacity-50 cursor-not-allowed',
  className  // permite override desde el padre
)}>
```

### 8.0.4 — Componentes base reutilizables con Tailwind

Antes de construir el CRUD, crea tu "design system" mínimo:

**`src/components/ui/Button.jsx`** — Botón tipado con variantes:
```jsx
import { cn } from '../../lib/utils';

const variants = {
  primary: 'bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500',
  secondary: 'bg-gray-100 text-gray-700 hover:bg-gray-200 focus:ring-gray-400',
  danger: 'bg-red-600 text-white hover:bg-red-700 focus:ring-red-500',
  ghost: 'text-gray-600 hover:bg-gray-100 focus:ring-gray-400',
};

const sizes = {
  sm: 'px-3 py-1.5 text-sm',
  md: 'px-4 py-2 text-sm',
  lg: 'px-6 py-3 text-base',
};

export default function Button({
  variant = 'primary',
  size = 'md',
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
        'inline-flex items-center gap-2 rounded-lg font-medium',
        'transition-colors duration-200',
        'focus:outline-none focus:ring-2 focus:ring-offset-2',
        'disabled:opacity-50 disabled:cursor-not-allowed',
        variants[variant],
        sizes[size],
        className
      )}
      {...props}
    >
      {loading && (
        <svg className="animate-spin h-4 w-4" fill="none" viewBox="0 0 24 24">
          <circle className="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4"/>
          <path className="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.37 0 0 5.37 0 12h4z"/>
        </svg>
      )}
      {children}
    </button>
  );
}
```

**`src/components/ui/Input.jsx`** — Input accesible:
```jsx
import { cn } from '../../lib/utils';

export default function Input({ label, error, className, id, ...props }) {
  const inputId = id || label?.toLowerCase().replace(/\s/g, '-');
  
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
          'w-full rounded-lg border px-3 py-2 text-sm',
          'transition-colors duration-200',
          'focus:outline-none focus:ring-2 focus:ring-offset-1',
          error
            ? 'border-red-400 focus:ring-red-400'
            : 'border-gray-300 focus:ring-blue-500 focus:border-blue-500',
          className
        )}
        {...props}
      />
      {error && (
        <p className="text-xs text-red-500 mt-0.5">{error}</p>
      )}
    </div>
  );
}
```

---

## 🔧 8.1 — Arquitectura del módulo CRUD

> **Concepto reforzado:** Separación de responsabilidades. Los componentes no hablan con la API directamente.

### 8.1.1 — Estructura de archivos

```
src/
├── components/
│   ├── Menu.jsx                    ← Enlace al módulo CRUD
│   ├── ui/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Modal.jsx
│   │   ├── Badge.jsx
│   │   └── Toast.jsx
│   └── products/
│       ├── ProductList.jsx         ← READ: tabla/grid de productos
│       ├── ProductCard.jsx         ← Tarjeta individual
│       ├── ProductForm.jsx         ← CREATE y UPDATE: formulario
│       ├── ProductDeleteModal.jsx  ← DELETE: confirmación
│       └── ProductFilters.jsx      ← Filtrado por categoría
├── pages/
│   └── ProductsPage.jsx            ← Página principal (orquestador)
├── hooks/
│   └── useProducts.js              ← Custom hook: toda la lógica
├── services/
│   └── productsService.js          ← Capa de comunicación con la API
├── lib/
│   └── utils.js                    ← cn() y helpers
└── __tests__/
    ├── services/
    │   └── productsService.test.js
    ├── hooks/
    │   └── useProducts.test.js
    └── components/
        ├── ProductList.test.jsx
        ├── ProductForm.test.jsx
        └── ProductDeleteModal.test.jsx
```

### 8.1.2 — Por qué esta arquitectura

La **capa de servicios** (`productsService.js`) aísla la API. Si mañana cambias de FakeStore a tu propio backend, solo tocas un archivo. Los componentes no saben de dónde vienen los datos.

El **custom hook** (`useProducts.js`) concentra toda la lógica de estado: loading, error, datos, operaciones. Los componentes solo reciben datos y llaman funciones. Esto hace los componentes testeables de forma aislada.

---

## 🌐 8.2 — Capa de Servicios (Service Layer)

**`src/services/productsService.js`**

```js
// 📌 Concepto reforzado: Módulo ES, no clase. Funciones puras.
// La capa de servicio es un contrato: recibe datos, devuelve datos.

const BASE_URL = 'https://fakestoreapi.com';

// Helper interno: centraliza el manejo de errores de red
async function fetchWithError(url, options = {}) {
  const response = await fetch(url, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  });

  if (!response.ok) {
    // Lanza un Error con información útil para el catch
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
  return fetchWithError(`${BASE_URL}/products/category/${encodeURIComponent(category)}`);
}

// ── CREATE ────────────────────────────────────────────────────────────────

export async function createProduct(productData) {
  return fetchWithError(`${BASE_URL}/products`, {
    method: 'POST',
    body: JSON.stringify(productData),
  });
}

// ── UPDATE ────────────────────────────────────────────────────────────────

export async function updateProduct(id, productData) {
  return fetchWithError(`${BASE_URL}/products/${id}`, {
    method: 'PUT',
    body: JSON.stringify(productData),
  });
}

// ── DELETE ────────────────────────────────────────────────────────────────

export async function deleteProduct(id) {
  return fetchWithError(`${BASE_URL}/products/${id}`, {
    method: 'DELETE',
  });
}
```

---

## 🪝 8.3 — Custom Hook: useProducts

> **Concepto reforzado:** useState, useEffect, useCallback, manejo de errores, estado de carga.

**`src/hooks/useProducts.js`**

```js
import { useState, useEffect, useCallback } from 'react';
import {
  getAllProducts,
  createProduct,
  updateProduct,
  deleteProduct,
  getCategories,
  getProductsByCategory,
} from '../services/productsService';

// Estado inicial centralizado — fácil de razonar y testear
const initialState = {
  products: [],
  categories: [],
  loading: false,
  error: null,
  selectedCategory: 'all',
};

export function useProducts() {
  const [state, setState] = useState(initialState);

  // Helper para updates parciales (evita repetición de spread)
  const update = useCallback((partial) => {
    setState(prev => ({ ...prev, ...partial }));
  }, []);

  // ── Fetching ──────────────────────────────────────────────────────────

  const fetchProducts = useCallback(async (category = 'all') => {
    update({ loading: true, error: null });
    try {
      const [products, categories] = await Promise.all([
        category === 'all'
          ? getAllProducts()
          : getProductsByCategory(category),
        getCategories(),
      ]);
      update({ products, categories, loading: false, selectedCategory: category });
    } catch (err) {
      update({ loading: false, error: err.message || 'Error al cargar productos' });
    }
  }, [update]);

  // Carga inicial — useEffect con array vacío = componentDidMount
  useEffect(() => {
    fetchProducts();
  }, [fetchProducts]);

  // ── CRUD Operations ───────────────────────────────────────────────────

  const addProduct = useCallback(async (productData) => {
    update({ loading: true, error: null });
    try {
      const newProduct = await createProduct(productData);
      // FakeStore devuelve el objeto con id asignado
      // En producción real actualizaríamos el cache; aquí optimistic update:
      update({
        products: [{ ...productData, id: newProduct.id }, ...state.products],
        loading: false,
      });
      return { success: true, data: newProduct };
    } catch (err) {
      update({ loading: false, error: err.message });
      return { success: false, error: err.message };
    }
  }, [state.products, update]);

  const editProduct = useCallback(async (id, productData) => {
    update({ loading: true, error: null });
    try {
      const updated = await updateProduct(id, productData);
      update({
        products: state.products.map(p => p.id === id ? { ...p, ...productData } : p),
        loading: false,
      });
      return { success: true, data: updated };
    } catch (err) {
      update({ loading: false, error: err.message });
      return { success: false, error: err.message };
    }
  }, [state.products, update]);

  const removeProduct = useCallback(async (id) => {
    update({ loading: true, error: null });
    try {
      await deleteProduct(id);
      update({
        products: state.products.filter(p => p.id !== id),
        loading: false,
      });
      return { success: true };
    } catch (err) {
      update({ loading: false, error: err.message });
      return { success: false, error: err.message };
    }
  }, [state.products, update]);

  const filterByCategory = useCallback((category) => {
    fetchProducts(category);
  }, [fetchProducts]);

  return {
    ...state,
    addProduct,
    editProduct,
    removeProduct,
    filterByCategory,
    refetch: fetchProducts,
  };
}
```

---

## 🖥️ 8.4 — Componentes de UI

### 8.4.1 — ProductsPage (orquestador)

**`src/pages/ProductsPage.jsx`**

```jsx
import { useState } from 'react';
import { useProducts } from '../hooks/useProducts';
import ProductList from '../components/products/ProductList';
import ProductForm from '../components/products/ProductForm';
import ProductDeleteModal from '../components/products/ProductDeleteModal';
import ProductFilters from '../components/products/ProductFilters';
import Button from '../components/ui/Button';
import Toast from '../components/ui/Toast';

export default function ProductsPage() {
  const {
    products, categories, loading, error,
    selectedCategory, addProduct, editProduct,
    removeProduct, filterByCategory,
  } = useProducts();

  const [modal, setModal] = useState({ type: null, product: null });
  const [toast, setToast] = useState(null);

  const showToast = (message, type = 'success') => {
    setToast({ message, type });
    setTimeout(() => setToast(null), 3500);
  };

  const handleCreate = async (data) => {
    const result = await addProduct(data);
    if (result.success) {
      showToast('Producto creado correctamente');
      setModal({ type: null, product: null });
    } else {
      showToast(result.error, 'error');
    }
  };

  const handleEdit = async (data) => {
    const result = await editProduct(modal.product.id, data);
    if (result.success) {
      showToast('Producto actualizado');
      setModal({ type: null, product: null });
    } else {
      showToast(result.error, 'error');
    }
  };

  const handleDelete = async () => {
    const result = await removeProduct(modal.product.id);
    if (result.success) {
      showToast('Producto eliminado');
      setModal({ type: null, product: null });
    } else {
      showToast(result.error, 'error');
    }
  };

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Header */}
      <div className="bg-white border-b border-gray-200 px-6 py-4">
        <div className="max-w-7xl mx-auto flex items-center justify-between">
          <div>
            <h1 className="text-2xl font-bold text-gray-900">Gestión de Productos</h1>
            <p className="text-sm text-gray-500 mt-0.5">
              {products.length} productos · FakeStore API
            </p>
          </div>
          <Button onClick={() => setModal({ type: 'create', product: null })}>
            + Nuevo Producto
          </Button>
        </div>
      </div>

      {/* Contenido */}
      <div className="max-w-7xl mx-auto px-6 py-6">

        {/* Error banner */}
        {error && (
          <div className="mb-4 p-4 bg-red-50 border border-red-200 rounded-lg text-red-700 text-sm">
            ⚠️ {error}
          </div>
        )}

        {/* Filtros */}
        <ProductFilters
          categories={categories}
          selected={selectedCategory}
          onSelect={filterByCategory}
        />

        {/* Lista */}
        <ProductList
          products={products}
          loading={loading}
          onEdit={(product) => setModal({ type: 'edit', product })}
          onDelete={(product) => setModal({ type: 'delete', product })}
        />
      </div>

      {/* Modales */}
      {(modal.type === 'create' || modal.type === 'edit') && (
        <ProductForm
          product={modal.product}
          onSubmit={modal.type === 'create' ? handleCreate : handleEdit}
          onClose={() => setModal({ type: null, product: null })}
          loading={loading}
        />
      )}

      {modal.type === 'delete' && (
        <ProductDeleteModal
          product={modal.product}
          onConfirm={handleDelete}
          onClose={() => setModal({ type: null, product: null })}
          loading={loading}
        />
      )}

      {/* Toast notifications */}
      {toast && <Toast message={toast.message} type={toast.type} />}
    </div>
  );
}
```

### 8.4.2 — ProductList (READ)

**`src/components/products/ProductList.jsx`**

```jsx
import ProductCard from './ProductCard';

// Skeleton de carga — mejor UX que un spinner genérico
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
        <p className="text-gray-500 text-sm">No hay productos en esta categoría</p>
      </div>
    );
  }

  return (
    <div
      role="list"
      aria-label="Lista de productos"
      className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4 mt-4"
    >
      {products.map(product => (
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

### 8.4.3 — ProductForm (CREATE + UPDATE)

**`src/components/products/ProductForm.jsx`**

```jsx
import { useState, useEffect } from 'react';
import Button from '../ui/Button';
import Input from '../ui/Input';

// Validación pura — sin librería, para reforzar el concepto
function validate(values) {
  const errors = {};
  if (!values.title?.trim()) errors.title = 'El título es requerido';
  if (!values.price || isNaN(values.price) || Number(values.price) <= 0)
    errors.price = 'Precio debe ser mayor a 0';
  if (!values.category?.trim()) errors.category = 'La categoría es requerida';
  if (!values.description?.trim()) errors.description = 'La descripción es requerida';
  return errors;
}

const emptyForm = { title: '', price: '', category: '', description: '', image: '' };

export default function ProductForm({ product, onSubmit, onClose, loading }) {
  const [values, setValues] = useState(emptyForm);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});

  const isEditing = Boolean(product);

  // Popula el formulario cuando se edita
  useEffect(() => {
    if (product) {
      setValues({
        title: product.title || '',
        price: product.price?.toString() || '',
        category: product.category || '',
        description: product.description || '',
        image: product.image || '',
      });
    }
  }, [product]);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues(prev => ({ ...prev, [name]: value }));
    // Limpia el error del campo al escribir
    if (errors[name]) setErrors(prev => ({ ...prev, [name]: undefined }));
  };

  const handleBlur = (e) => {
    setTouched(prev => ({ ...prev, [e.target.name]: true }));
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
    // Overlay
    <div
      className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4"
      role="dialog"
      aria-modal="true"
      aria-labelledby="form-title"
    >
      <div className="bg-white rounded-2xl shadow-xl w-full max-w-lg max-h-[90vh] overflow-y-auto">
        {/* Header del modal */}
        <div className="flex items-center justify-between p-6 border-b border-gray-100">
          <h2 id="form-title" className="text-lg font-semibold text-gray-900">
            {isEditing ? 'Editar Producto' : 'Nuevo Producto'}
          </h2>
          <button
            onClick={onClose}
            aria-label="Cerrar"
            className="text-gray-400 hover:text-gray-600 transition-colors rounded-lg p-1"
          >
            ✕
          </button>
        </div>

        {/* Formulario */}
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
            <label className="text-sm font-medium text-gray-700">Descripción</label>
            <textarea
              name="description"
              rows={3}
              value={values.description}
              onChange={handleChange}
              onBlur={handleBlur}
              placeholder="Descripción del producto..."
              className={`w-full rounded-lg border px-3 py-2 text-sm resize-none
                focus:outline-none focus:ring-2 focus:ring-offset-1
                ${touched.description && errors.description
                  ? 'border-red-400 focus:ring-red-400'
                  : 'border-gray-300 focus:ring-blue-500'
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

          {/* Acciones */}
          <div className="flex gap-3 pt-2">
            <Button type="button" variant="secondary" onClick={onClose} className="flex-1">
              Cancelar
            </Button>
            <Button type="submit" loading={loading} className="flex-1">
              {isEditing ? 'Guardar cambios' : 'Crear producto'}
            </Button>
          </div>
        </form>
      </div>
    </div>
  );
}
```

### 8.4.4 — ProductDeleteModal (DELETE)

**`src/components/products/ProductDeleteModal.jsx`**

```jsx
import Button from '../ui/Button';

export default function ProductDeleteModal({ product, onConfirm, onClose, loading }) {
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
            <strong className="text-gray-700">"{product?.title}"</strong>
            {' '}será eliminado permanentemente. Esta acción no se puede deshacer.
          </p>
        </div>

        <div className="flex gap-3">
          <Button variant="secondary" onClick={onClose} className="flex-1">
            Cancelar
          </Button>
          <Button variant="danger" loading={loading} onClick={onConfirm} className="flex-1">
            Sí, eliminar
          </Button>
        </div>
      </div>
    </div>
  );
}
```

---

## 🧪 8.5 — Testing Completo (Vitest + React Testing Library)

### 8.5.1 — Setup de testing

```bash
pnpm add -D vitest @testing-library/react @testing-library/user-event @testing-library/jest-dom jsdom
```

**`vite.config.js`** — agrega el bloque `test`:
```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/setupTests.js'],
    css: false,
  },
});
```

**`src/setupTests.js`**:
```js
import '@testing-library/jest-dom';
```

**`package.json`** — agrega script:
```json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest run --coverage"
  }
}
```

### 8.5.2 — Test de la capa de servicios

**`src/__tests__/services/productsService.test.js`**

```js
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
import {
  getAllProducts,
  getProductById,
  createProduct,
  updateProduct,
  deleteProduct,
  getCategories,
} from '../../services/productsService';

// Mock global de fetch — controlamos totalmente la red
const mockFetch = vi.fn();
global.fetch = mockFetch;

function mockResponse(data, ok = true, status = 200) {
  return Promise.resolve({
    ok,
    status,
    statusText: ok ? 'OK' : 'Not Found',
    json: () => Promise.resolve(data),
  });
}

describe('productsService', () => {
  beforeEach(() => mockFetch.mockClear());

  // ── GET ALL ───────────────────────────────────────────────────────────
  describe('getAllProducts()', () => {
    it('devuelve lista de productos correctamente', async () => {
      const fakeProducts = [{ id: 1, title: 'Test' }];
      mockFetch.mockReturnValue(mockResponse(fakeProducts));

      const result = await getAllProducts();

      expect(mockFetch).toHaveBeenCalledWith(
        'https://fakestoreapi.com/products',
        expect.objectContaining({ headers: expect.any(Object) })
      );
      expect(result).toEqual(fakeProducts);
    });

    it('agrega ?limit= cuando se pasa el parámetro', async () => {
      mockFetch.mockReturnValue(mockResponse([]));
      await getAllProducts(5);
      expect(mockFetch).toHaveBeenCalledWith(
        'https://fakestoreapi.com/products?limit=5',
        expect.any(Object)
      );
    });

    it('lanza Error cuando el servidor responde con error HTTP', async () => {
      mockFetch.mockReturnValue(mockResponse(null, false, 500));
      await expect(getAllProducts()).rejects.toThrow('HTTP 500');
    });
  });

  // ── GET BY ID ────────────────────────────────────────────────────────
  describe('getProductById()', () => {
    it('llama al endpoint correcto con el id', async () => {
      mockFetch.mockReturnValue(mockResponse({ id: 7 }));
      const result = await getProductById(7);
      expect(mockFetch).toHaveBeenCalledWith(
        'https://fakestoreapi.com/products/7',
        expect.any(Object)
      );
      expect(result.id).toBe(7);
    });

    it('lanza Error cuando el producto no existe (404)', async () => {
      mockFetch.mockReturnValue(mockResponse(null, false, 404));
      await expect(getProductById(999)).rejects.toThrow('HTTP 404');
    });
  });

  // ── CREATE ───────────────────────────────────────────────────────────
  describe('createProduct()', () => {
    it('envía POST con el body correcto', async () => {
      const newProduct = { title: 'Nuevo', price: 10, category: 'test' };
      mockFetch.mockReturnValue(mockResponse({ id: 21, ...newProduct }));

      const result = await createProduct(newProduct);

      expect(mockFetch).toHaveBeenCalledWith(
        'https://fakestoreapi.com/products',
        expect.objectContaining({
          method: 'POST',
          body: JSON.stringify(newProduct),
        })
      );
      expect(result.id).toBe(21);
    });
  });

  // ── UPDATE ───────────────────────────────────────────────────────────
  describe('updateProduct()', () => {
    it('envía PUT al endpoint del producto con los datos', async () => {
      const updates = { title: 'Editado', price: 99 };
      mockFetch.mockReturnValue(mockResponse({ id: 3, ...updates }));

      await updateProduct(3, updates);

      expect(mockFetch).toHaveBeenCalledWith(
        'https://fakestoreapi.com/products/3',
        expect.objectContaining({
          method: 'PUT',
          body: JSON.stringify(updates),
        })
      );
    });
  });

  // ── DELETE ───────────────────────────────────────────────────────────
  describe('deleteProduct()', () => {
    it('envía DELETE al endpoint correcto', async () => {
      mockFetch.mockReturnValue(mockResponse({ id: 5 }));
      await deleteProduct(5);
      expect(mockFetch).toHaveBeenCalledWith(
        'https://fakestoreapi.com/products/5',
        expect.objectContaining({ method: 'DELETE' })
      );
    });

    it('lanza Error si el DELETE falla', async () => {
      mockFetch.mockReturnValue(mockResponse(null, false, 403));
      await expect(deleteProduct(1)).rejects.toThrow('HTTP 403');
    });
  });

  // ── CATEGORÍAS ───────────────────────────────────────────────────────
  describe('getCategories()', () => {
    it('devuelve array de categorías', async () => {
      const cats = ['electronics', 'jewelery'];
      mockFetch.mockReturnValue(mockResponse(cats));
      const result = await getCategories();
      expect(result).toEqual(cats);
    });
  });
});
```

### 8.5.3 — Test del Custom Hook

**`src/__tests__/hooks/useProducts.test.js`**

```js
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { useProducts } from '../../hooks/useProducts';
import * as service from '../../services/productsService';

// Mock del módulo de servicios completo
vi.mock('../../services/productsService');

const fakeProducts = [
  { id: 1, title: 'Producto A', price: 10, category: 'electronics', description: 'desc', image: '' },
  { id: 2, title: 'Producto B', price: 20, category: 'jewelery', description: 'desc', image: '' },
];
const fakeCategories = ['electronics', 'jewelery'];

describe('useProducts', () => {
  beforeEach(() => {
    vi.resetAllMocks();
    service.getAllProducts.mockResolvedValue(fakeProducts);
    service.getCategories.mockResolvedValue(fakeCategories);
    service.getProductsByCategory.mockResolvedValue([fakeProducts[0]]);
    service.createProduct.mockResolvedValue({ id: 99, title: 'Nuevo' });
    service.updateProduct.mockResolvedValue({ id: 1, title: 'Editado' });
    service.deleteProduct.mockResolvedValue({ id: 1 });
  });

  it('carga productos y categorías al montar', async () => {
    const { result } = renderHook(() => useProducts());
    // Inicialmente loading es true
    expect(result.current.loading).toBe(true);

    // Esperamos a que se resuelva el fetch
    await act(async () => {});

    expect(result.current.products).toEqual(fakeProducts);
    expect(result.current.categories).toEqual(fakeCategories);
    expect(result.current.loading).toBe(false);
    expect(result.current.error).toBeNull();
  });

  it('maneja error en la carga inicial', async () => {
    service.getAllProducts.mockRejectedValue(new Error('Network error'));
    const { result } = renderHook(() => useProducts());

    await act(async () => {});

    expect(result.current.error).toBe('Network error');
    expect(result.current.products).toEqual([]);
  });

  it('addProduct agrega el nuevo producto al estado', async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {}); // carga inicial

    const newProductData = { title: 'Nuevo', price: 50, category: 'test', description: 'x', image: '' };

    await act(async () => {
      const res = await result.current.addProduct(newProductData);
      expect(res.success).toBe(true);
    });

    expect(result.current.products.some(p => p.title === 'Nuevo')).toBe(true);
  });

  it('editProduct actualiza el producto en el estado local', async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {});

    await act(async () => {
      await result.current.editProduct(1, { title: 'Editado', price: 99, category: 'electronics', description: 'x', image: '' });
    });

    const edited = result.current.products.find(p => p.id === 1);
    expect(edited.title).toBe('Editado');
  });

  it('removeProduct elimina el producto del estado local', async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {});

    await act(async () => {
      const res = await result.current.removeProduct(1);
      expect(res.success).toBe(true);
    });

    expect(result.current.products.find(p => p.id === 1)).toBeUndefined();
  });

  it('filterByCategory filtra correctamente por categoría', async () => {
    const { result } = renderHook(() => useProducts());
    await act(async () => {});

    await act(async () => {
      result.current.filterByCategory('electronics');
    });
    await act(async () => {});

    expect(service.getProductsByCategory).toHaveBeenCalledWith('electronics');
    expect(result.current.selectedCategory).toBe('electronics');
  });
});
```

### 8.5.4 — Test del Componente ProductForm

**`src/__tests__/components/ProductForm.test.jsx`**

```jsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import ProductForm from '../../components/products/ProductForm';

const mockOnSubmit = vi.fn();
const mockOnClose = vi.fn();

const defaultProps = {
  product: null,
  onSubmit: mockOnSubmit,
  onClose: mockOnClose,
  loading: false,
};

describe('ProductForm', () => {
  beforeEach(() => {
    mockOnSubmit.mockClear();
    mockOnClose.mockClear();
  });

  it('renderiza el formulario de creación correctamente', () => {
    render(<ProductForm {...defaultProps} />);
    expect(screen.getByRole('dialog')).toBeInTheDocument();
    expect(screen.getByText('Nuevo Producto')).toBeInTheDocument();
    expect(screen.getByLabelText(/título/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/precio/i)).toBeInTheDocument();
  });

  it('pre-popula los campos cuando se edita un producto', () => {
    const product = { id: 1, title: 'Laptop', price: 999, category: 'electronics', description: 'Buena laptop', image: '' };
    render(<ProductForm {...defaultProps} product={product} />);
    expect(screen.getByDisplayValue('Laptop')).toBeInTheDocument();
    expect(screen.getByDisplayValue('999')).toBeInTheDocument();
  });

  it('muestra errores de validación cuando el formulario está incompleto', async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);

    // Intenta enviar sin llenar campos
    await user.click(screen.getByRole('button', { name: /crear producto/i }));

    await waitFor(() => {
      expect(screen.getByText(/título es requerido/i)).toBeInTheDocument();
      expect(screen.getByText(/precio debe ser mayor/i)).toBeInTheDocument();
    });

    expect(mockOnSubmit).not.toHaveBeenCalled();
  });

  it('llama a onSubmit con los datos correctos al completar el formulario', async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);

    await user.type(screen.getByLabelText(/título/i), 'Nuevo Producto Test');
    await user.type(screen.getByLabelText(/precio/i), '49.99');
    await user.type(screen.getByLabelText(/categoría/i), 'electronics');
    await user.type(screen.getByLabelText(/descripción/i), 'Descripción de prueba');

    await user.click(screen.getByRole('button', { name: /crear producto/i }));

    await waitFor(() => {
      expect(mockOnSubmit).toHaveBeenCalledWith(
        expect.objectContaining({
          title: 'Nuevo Producto Test',
          price: 49.99,
          category: 'electronics',
          description: 'Descripción de prueba',
        })
      );
    });
  });

  it('llama a onClose al presionar Cancelar', async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);
    await user.click(screen.getByRole('button', { name: /cancelar/i }));
    expect(mockOnClose).toHaveBeenCalledOnce();
  });

  it('muestra spinner de carga cuando loading=true', () => {
    render(<ProductForm {...defaultProps} loading={true} />);
    // El botón de submit debe estar deshabilitado
    const submitBtn = screen.getByRole('button', { name: /crear producto/i });
    expect(submitBtn).toBeDisabled();
  });

  it('no envía precios negativos o cero', async () => {
    const user = userEvent.setup();
    render(<ProductForm {...defaultProps} />);

    await user.type(screen.getByLabelText(/precio/i), '-5');
    await user.click(screen.getByRole('button', { name: /crear producto/i }));

    await waitFor(() => {
      expect(screen.getByText(/precio debe ser mayor/i)).toBeInTheDocument();
    });
    expect(mockOnSubmit).not.toHaveBeenCalled();
  });
});
```

### 8.5.5 — Test del Modal de Confirmación de Eliminación

**`src/__tests__/components/ProductDeleteModal.test.jsx`**

```jsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import ProductDeleteModal from '../../components/products/ProductDeleteModal';

const mockProduct = { id: 1, title: 'Producto de Prueba' };
const mockOnConfirm = vi.fn();
const mockOnClose = vi.fn();

describe('ProductDeleteModal', () => {
  beforeEach(() => {
    mockOnConfirm.mockClear();
    mockOnClose.mockClear();
  });

  it('muestra el nombre del producto a eliminar', () => {
    render(
      <ProductDeleteModal
        product={mockProduct}
        onConfirm={mockOnConfirm}
        onClose={mockOnClose}
        loading={false}
      />
    );
    expect(screen.getByText(/Producto de Prueba/i)).toBeInTheDocument();
    expect(screen.getByRole('alertdialog')).toBeInTheDocument();
  });

  it('llama a onConfirm al hacer clic en "Sí, eliminar"', async () => {
    const user = userEvent.setup();
    render(
      <ProductDeleteModal
        product={mockProduct}
        onConfirm={mockOnConfirm}
        onClose={mockOnClose}
        loading={false}
      />
    );
    await user.click(screen.getByRole('button', { name: /sí, eliminar/i }));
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
      />
    );
    await user.click(screen.getByRole('button', { name: /cancelar/i }));
    expect(mockOnClose).toHaveBeenCalledOnce();
  });

  it('deshabilita el botón de confirmación cuando loading=true', () => {
    render(
      <ProductDeleteModal
        product={mockProduct}
        onConfirm={mockOnConfirm}
        onClose={mockOnClose}
        loading={true}
      />
    );
    expect(screen.getByRole('button', { name: /sí, eliminar/i })).toBeDisabled();
  });
});
```

### 8.5.6 — Test de integración: ProductsPage

**`src/__tests__/components/ProductsPage.test.jsx`**

```jsx
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import ProductsPage from '../../pages/ProductsPage';
import * as service from '../../services/productsService';

vi.mock('../../services/productsService');

const fakeProducts = [
  { id: 1, title: 'Laptop Gaming', price: 999, category: 'electronics', description: 'Desc', image: '', rating: { rate: 4.5, count: 10 } },
];

describe('ProductsPage — integración', () => {
  beforeEach(() => {
    vi.resetAllMocks();
    service.getAllProducts.mockResolvedValue(fakeProducts);
    service.getCategories.mockResolvedValue(['electronics']);
    service.createProduct.mockResolvedValue({ id: 21, title: 'Nuevo' });
    service.updateProduct.mockResolvedValue({ id: 1 });
    service.deleteProduct.mockResolvedValue({ id: 1 });
  });

  it('muestra los productos tras la carga', async () => {
    render(<ProductsPage />);
    await waitFor(() => {
      expect(screen.getByText('Laptop Gaming')).toBeInTheDocument();
    });
  });

  it('abre el modal de creación al hacer clic en "+ Nuevo Producto"', async () => {
    const user = userEvent.setup();
    render(<ProductsPage />);
    await waitFor(() => screen.getByText('Laptop Gaming'));

    await user.click(screen.getByRole('button', { name: /nuevo producto/i }));
    expect(screen.getByRole('dialog')).toBeInTheDocument();
    expect(screen.getByText('Nuevo Producto')).toBeInTheDocument();
  });

  it('muestra error banner cuando la carga falla', async () => {
    service.getAllProducts.mockRejectedValue(new Error('Network error'));
    render(<ProductsPage />);
    await waitFor(() => {
      expect(screen.getByText(/network error/i)).toBeInTheDocument();
    });
  });
});
```

---

## 🔗 8.6 — Integración con Menu.jsx

**`src/components/Menu.jsx`** — agrega la entrada al CRUD:

```jsx
import { NavLink } from 'react-router-dom';

const menuItems = [
  // ... tus items existentes ...
  {
    path: '/products',
    label: '🛒 CRUD Productos',
    description: 'FakeStore API · Tailwind · Testing',
    phase: 'Fase 8',
  },
];

export default function Menu() {
  return (
    <nav className="p-4 space-y-2">
      {menuItems.map((item) => (
        <NavLink
          key={item.path}
          to={item.path}
          className={({ isActive }) =>
            `flex items-center gap-3 px-4 py-3 rounded-xl transition-all ${
              isActive
                ? 'bg-blue-600 text-white shadow-md'
                : 'text-gray-700 hover:bg-gray-100'
            }`
          }
        >
          <div>
            <p className="font-medium text-sm">{item.label}</p>
            {item.description && (
              <p className={`text-xs opacity-70`}>{item.description}</p>
            )}
          </div>
          <span className="ml-auto text-xs opacity-50">{item.phase}</span>
        </NavLink>
      ))}
    </nav>
  );
}
```

**`src/App.jsx`** — registra la ruta:

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Menu from './components/Menu';
import ProductsPage from './pages/ProductsPage';

export default function App() {
  return (
    <BrowserRouter>
      <div className="flex min-h-screen">
        <aside className="w-64 border-r border-gray-200 bg-white">
          <Menu />
        </aside>
        <main className="flex-1">
          <Routes>
            <Route path="/products" element={<ProductsPage />} />
            {/* tus otras rutas */}
          </Routes>
        </main>
      </div>
    </BrowserRouter>
  );
}
```

---

## ✅ 8.7 — Checklist de la Fase

Antes de considerar esta fase completa, verifica:

**Tailwind CSS**
- [ ] Tailwind instalado y funcional (`pnpm dev` sin errores)
- [ ] Componentes `Button` e `Input` creados con variantes
- [ ] Función `cn()` usando `clsx` + `tailwind-merge`
- [ ] Grid responsivo en `ProductList`

**CRUD**
- [ ] GET: lista de productos con skeleton de carga
- [ ] GET: filtrado por categoría
- [ ] POST: formulario de creación con validación
- [ ] PUT: formulario de edición con datos pre-cargados
- [ ] DELETE: modal de confirmación
- [ ] Toast de feedback en cada operación
- [ ] Error banner cuando la API falla

**Arquitectura**
- [ ] Capa de servicios aislada (`productsService.js`)
- [ ] Custom hook (`useProducts.js`) con toda la lógica de estado
- [ ] Componentes solo reciben props y llaman callbacks
- [ ] Ruta `/products` enlazada desde `Menu.jsx`

**Testing**
- [ ] `productsService.test.js`: todos los métodos CRUD + errores HTTP
- [ ] `useProducts.test.js`: estado inicial, operaciones exitosas, manejo de errores
- [ ] `ProductForm.test.jsx`: renderizado, validación, submit, loading
- [ ] `ProductDeleteModal.test.jsx`: renderizado, confirm, cancel, loading
- [ ] `ProductsPage.test.jsx`: integración completa
- [ ] `pnpm test` pasa al 100%

---

## 📚 Conceptos Reforzados de Fases Anteriores

| Concepto | Fase original | Dónde aparece en la Fase 8 |
|----------|--------------|---------------------------|
| `useState` | Fase 2 | Estado del hook, del formulario, de los modales |
| `useEffect` | Fase 2 | Carga inicial de productos |
| `useCallback` | Fase 5 | Operaciones CRUD memoizadas |
| Props y componentes | Fase 1 | Todos los componentes reciben props |
| Renderizado condicional | Fase 1 | Skeleton, error banner, modales |
| `.map()` en listas | Fase 1 | `ProductList` itera sobre productos |
| Eventos (onClick, onChange) | Fase 2 | Formularios, botones |
| React Router | Fase 3 | Ruta `/products` en `App.jsx` |
| Custom Hooks | Fase 4 | `useProducts.js` |
| Separación de capas | Fase 4 | Service → Hook → Component |
| Testing (Vitest + RTL) | Fase 6 | Tests de servicios, hooks y componentes |

---

## 🚀 Retos Extra (Para el que quiera más)

1. **Paginación:** FakeStore soporta `?limit=N`. Agrega paginación con botones "Anterior / Siguiente" o un scroll infinito.
2. **React Query:** Migra el `useProducts` custom hook a TanStack Query (`useQuery` + `useMutation`). Compara el código resultante.
3. **Zustand:** Mueve el estado a un store de Zustand para practicar estado global.
4. **Optimistic Updates reales:** En vez de hacer un re-fetch, actualiza el estado local antes de confirmar con el servidor. ¿Qué pasa si el servidor falla?
5. **TypeScript:** Agrega tipos a `productsService.ts` y `useProducts.ts`. Observa cómo el tipado elimina bugs antes de correr el código.
6. **MSW (Mock Service Worker):** Reemplaza los `vi.mock` del servicio por intercepción real de red con MSW para tests más realistas.
