
El objetivo de estas reglas es mantener una estructura de desarrollo consistente, mantenible y fácil de comprender para todos los integrantes del equipo, en el proyecto Vue.js.

Las reglas deberán ser respetadas por cualquier código que se incorpore al proyecto, incluyendo código generado con herramientas de inteligencia artificial. La forma (formato/estilo del código) se define en la **Guía de estilo de programación**; este documento define el fondo: qué debe hacer o dónde debe vivir cada parte del código.

> Regla transversal: ningún commit se realiza sin que el código haya pasado antes por el formateador y el linter definidos en la Guía de estilo de programación (ver ese documento). Un commit con errores de formato o de lint se considera un commit incompleto.

---

## 1. Reglas para el tipado (TypeScript)

### 1.1. Funciones y métodos

Las funciones y métodos relacionados con la lógica de la aplicación deben definir los tipos de sus parámetros y retornos.

```typescript
function calculateTotal(price: number, tax: number): number {
  return price + tax;
}
```

### 1.2. Dominio de la aplicación

Siempre se deben tipar los elementos relacionados con el dominio de la aplicación: modelos, entidades, DTOs, contratos de API e interfaces.

```typescript
export interface BookInterface {
  id: number;
  title: string;
  category: string;
  price: number;
  stock: number;
}
```

### 1.3. Evitar `any`

Se debe evitar el uso de `any` cuando sea posible definir correctamente el tipo de la información. `any` desactiva el chequeo de tipos en ese punto del código y anula la principal ventaja de usar TypeScript.

```typescript
// Evitar
static show(req: any, res: any) { ... }

// Preferir
static show(req: Request, res: Response): void { ... }
```

### 1.4. Inferencia de tipos

No es necesario declarar explícitamente el tipo de variables locales cuando TypeScript pueda inferirlo con claridad. Esto aplica a variables locales obvias, prototipos rápidos o scripts pequeños; no aplica a elementos del dominio (ver 1.2).

```typescript
const age = 25;
```

---

## 2. Reglas para interfaces y DTOs

- Se utilizará `interface` principalmente para representar objetos y contratos de dominio.
- Se utilizará `type` para construir tipos más flexibles o compuestos (uniones, literales, intersecciones, enums).
- Las interfaces deberán almacenarse en `src/interfaces/`.
- Los DTOs deberán almacenarse en `src/dtos/`.
- Un DTO no se reescribe a mano copiando la interfaz: se deriva de ella con `Omit`/`Pick`, para que quede sincronizado si la interfaz cambia.
- No se debe usar la interfaz de dominio completa como tipo de entrada de un formulario de creación (por ejemplo, el `id` todavía no existe en ese punto).

```typescript
export interface BookInterface {
  id: number;
  title: string;
  category: string;
}

export type CreateBookDTO = Omit<BookInterface, 'id'>;

type Role = 'admin' | 'user' | 'guest';
```

---

## 3. Reglas para rutas

Las rutas deberán definirse dentro de `src/router/` y manejarse mediante Vue Router.

- Toda ruta debe estar asociada a una vista.
- Las rutas deben representar claramente la página a la cual permiten acceder.
- Se utilizarán parámetros dinámicos cuando sea necesario identificar un recurso específico (por ejemplo, `/books/:id`).
- La lógica de negocio no deberá escribirse directamente dentro de la definición de las rutas.
- La navegación interna del sitio siempre se realiza con el componente `RouterLink`; no se utiliza `<a href="">`, ya que este último recarga la página completa y rompe el comportamiento de la SPA.
- Cuando corresponda, podrán utilizarse funcionalidades adicionales de Vue Router: rutas con nombre, rutas anidadas, parámetros dinámicos, route guards, metadatos (`meta`) y lazy loading.

```typescript
{
  path: '/books/:id',
  name: 'book-show',
  component: () => import('@/views/book/BooksShowView.vue'),
}
```

---

## 4. Reglas para vistas

Las vistas representan las diferentes páginas de la aplicación y se almacenan en `src/views/`.

- Toda vista deberá desarrollarse como un Single File Component (SFC) utilizando archivos `.vue`.
- Las vistas deberán utilizar TypeScript.
- Una vista deberá enfocarse principalmente en la presentación e interacción con el usuario.
- La lógica de negocio reutilizable no deberá implementarse directamente en la vista; cuando exista una capa de servicios, la vista debe utilizarla.
- Si un dominio tiene más de una vista asociada, estas se agrupan en un subdirectorio con el nombre de ese dominio.

```
src/views/
└── book/
    ├── BooksIndexView.vue
    ├── BooksShowView.vue
    └── BooksCreateView.vue
```

---

## 5. Reglas para componentes

Los componentes deberán desarrollarse utilizando Single File Components (`.vue`), con la estructura:

```vue
<script setup lang="ts">
  // Lógica del componente
</script>

<template>
  <!-- Interfaz -->
</template>

<style>
  /* Estilos cuando sean necesarios */
</style>
```

- Cada componente deberá tener una responsabilidad claramente definida.
- Se utilizará `<script setup lang="ts">` (Composition API).
- La lógica reutilizable o de negocio deberá delegarse a la capa correspondiente (servicios, store), no vivir en el componente.
- Se utilizará `ref` cuando un dato necesite ser reactivo, y se accede/modifica mediante `.value` dentro del `<script>`.

```typescript
const count = ref(0);
count.value++;
```

---

## 6. Reglas para servicios

La lógica de negocio deberá separarse de las vistas mediante una capa de servicios, almacenada en `src/services/` (por ejemplo, `BookService.ts`).

- Las vistas no deberán conocer directamente cómo se almacenan u obtienen los datos cuando exista un servicio encargado de esta responsabilidad.
- Las operaciones de búsqueda, creación, modificación o transformación de datos deberán delegarse a los servicios correspondientes.
- Los métodos de los servicios deberán tener sus parámetros y retornos correctamente tipados.
- La lógica reutilizable deberá mantenerse fuera de los componentes y vistas; se evita duplicar lógica entre diferentes vistas.

```typescript
export class BookService {
  static getBooks(): BookInterface[] { /* ... */ }
  static getBookById(id: number): BookInterface | undefined { /* ... */ }
  static createBook(book: CreateBookDTO): void { /* ... */ }
}
```

En una vista se deberá preferir:

```typescript
// Correcto
const book = BookService.getBookById(id);

// Evitar dentro de la vista
const book = books.find((b) => b.id === bookId);
```

---

## 7. Reglas para el estado compartido (Pinia)

Los stores deberán almacenarse en `src/stores/`.

- Pinia deberá utilizarse únicamente cuando la información necesite ser compartida entre diferentes componentes o vistas. El estado que únicamente pertenece a un componente deberá mantenerse local.
- Los stores deberán utilizar `defineStore`, bajo el enfoque de **Setup Store**.
- El estado reactivo deberá manejarse mediante `ref`.
- Se deberá evitar duplicar el mismo estado en diferentes partes de la aplicación.

```typescript
export const useBookStore = defineStore('book', () => {
  const books = ref<BookInterface[]>([]);
  return { books };
});
```

El registro de Pinia se realiza en `main.ts`, antes de montar la aplicación:

```typescript
const app = createApp(App);
app.use(createPinia());
app.use(router);
app.mount('#app');
```

---

## 8. Reglas para modelos y entidades

Los atributos de las clases que representan entidades del dominio deberán ser privados. El acceso desde fuera de la clase se realiza mediante *getters* (y *setters* cuando el dato pueda modificarse), nunca accediendo al atributo directamente.

```typescript
// Evitar
export class Book {
  constructor(
    public id: number,
    public title: string,
    public Category: string, // inconsistencia de nombramiento
  ) {}
}

// Preferir
export class Book {
  constructor(
    private _id: number,
    private _title: string,
    private _category: string,
  ) {}

  get id(): number { return this._id; }
  get title(): string { return this._title; }
  get category(): string { return this._category; }
}
```

Si un método estático de consulta del modelo (por ejemplo, `findById`) crece en complejidad, deberá trasladarse a una clase dedicada (patrón repositorio) en lugar de sobrecargar el modelo.

---

## 9. Reglas de configuración y entorno

- Toda variable de entorno (URLs de API, llaves, flags de ambiente) se debe definir en un archivo `.env`, nunca escrita directamente en el código.
- El archivo `.env` no se sube al repositorio; se documenta su estructura en un `.env.example` sin valores sensibles.
- El código accede a las variables de entorno de forma tipada (no repitiendo `import.meta.env.LO_QUE_SEA` disperso por el proyecto), idealmente centralizado en un único archivo de configuración.

```
# .env.example
VITE_API_URL=
```

---

## 10. Responsabilidad del código (SRP)

Cada archivo, componente, servicio o módulo debe tener una responsabilidad claramente definida. Se deberá buscar aplicar el principio de *Single Responsibility Principle* (SRP):

- Las rutas se encargan de la navegación.
- Las vistas se encargan de representar páginas.
- Los componentes representan partes reutilizables de la interfaz.
- Los servicios contienen lógica reutilizable o de negocio.
- Los stores manejan estado compartido.
- Las interfaces y DTOs representan contratos de datos.

No aplica ejemplo de código adicional: esta regla se verifica revisando que cada archivo de las categorías anteriores cumpla únicamente su propia responsabilidad.

---

## 11. Reglas de nombramiento y consistencia

- Los métodos, funciones y variables se nombran en `camelCase` de forma consistente en toda la clase o archivo (evitar mezclar estilos, por ejemplo `Main_Point` junto a `show`).
- Los atributos de un objeto o modelo inician con minúscula (`category`, no `Category`).
- Las importaciones se organizan en orden alfabético.
- Si un archivo (rutas, controladores, servicios) acumula demasiadas responsabilidades o crece demasiado, se evalúa dividirlo en archivos más específicos.

```typescript
// Evitar
import { Book } from '../models/Book.js';
import { Router } from 'express';

// Preferir (orden alfabético)
import { Router } from 'express';
import { Book } from '../models/Book.js';
```

---

## 12. Reglas para código generado mediante IA

Las herramientas de inteligencia artificial pueden utilizarse como apoyo durante el desarrollo. Sin embargo:

- El desarrollador debe comprender el código incorporado al proyecto.
- El código generado deberá adaptarse a las reglas definidas por el equipo en este documento y en la Guía de estilo de programación.
- No se deberá incorporar código generado automáticamente que contradiga la arquitectura y los estándares establecidos en el proyecto.
- El objetivo no es únicamente que la aplicación funcione, sino que mantenga los patrones definidos por el equipo.