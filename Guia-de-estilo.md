# Guía de estilo de programación

Esta guía responde a la opción **(ii)**: explica cómo se debe usar el "linter" y el formateador escogidos en el proyecto Vue.js, en lugar de inventar un manual de estilo manual. Se optó por esta vía porque el estilo del código no debe depender de la memoria o el criterio individual de cada integrante del equipo: debe estar automatizado y ser imposible de saltar.

Las herramientas escogidas son **Prettier** (formateo) y **ESLint** (calidad de código), el mismo par de herramientas usado y ejecutado en clase sobre el proyecto base.

---

## 1. Prettier — formateador automático

### 1.1. Qué es y qué hace

Prettier es un formateador automático de código: reescribe el código para que siga un estilo consistente (indentación, comillas, punto y coma, longitud de línea, espaciado) sin que el desarrollador tenga que pensarlo.

**Qué no hace:** no corrige errores lógicos, no compila el proyecto y no optimiza el rendimiento. Solo formatea. Que el código esté formateado no significa que esté bien escrito; para eso existe ESLint (sección 2) y la revisión de código.

### 1.2. Qué cubre en este proyecto

Prettier se aplica sobre todos los tipos de archivo del proyecto: `.ts`, `.vue` (Single File Components), `.html`, `.css`, `.json` y `.md`.

### 1.3. Cómo se usa

- La configuración vive en un único archivo `.prettierrc` en la raíz del repositorio. Es la única configuración válida: no se usa formato personalizado del editor de cada integrante.
- Antes de cualquier commit, se debe correr Prettier sobre el código modificado.

```bash
# Revisar qué archivos no cumplen el formato (no los modifica)
npx prettier --check .

# Formatear automáticamente todos los archivos del proyecto
npx prettier --write .
```

- Se recomienda exponer estos comandos como scripts de `package.json`, para que todo el equipo los ejecute igual:

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

### 1.4. Ejemplo de efecto de Prettier

```typescript
// Antes (sin Prettier)
function hola( ){console.log("hola")}

// Después (con Prettier)
function hola() {
  console.log("hola");
}
```

---

## 2. ESLint — linter de calidad de código

### 2.1. Qué es y qué hace

ESLint es un "linter": analiza el código de forma estática (sin ejecutarlo) para detectar errores y malas prácticas antes de que lleguen a producción, y para mantener estándares de calidad definidos por el equipo.

### 2.2. Cómo se usa

- La configuración vive en `eslint.config.ts`, en la raíz del proyecto. Se modifica únicamente con acuerdo del equipo (la arquitectura del proyecto la aprueba); nadie desactiva una regla en su propio código para evitar una advertencia.
- ESLint se ejecuta antes de cualquier commit, después de Prettier.

```bash
# Analizar el proyecto y listar los problemas encontrados
npx eslint .

# Analizar y corregir automáticamente lo que se pueda corregir
npx eslint . --fix
```

- Scripts recomendados en `package.json`:

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

### 2.3. Qué reglas debe exigir como mínimo

- Prohibir el uso de `any` (`@typescript-eslint/no-explicit-any`).
- Prohibir variables o importaciones declaradas y no usadas (`no-unused-vars`).
- Exigir `===` en vez de `==`.
- Exigir tipado de retorno en funciones y métodos exportados.
- Detectar variables no definidas (por ejemplo, una variable mal escrita que ESLint marca como *"'nam' is not defined"*).

### 2.4. Ejemplo de aviso de ESLint

```typescript
// ESLint marca 'nam' como no definida
console.log(nam); // ❌ 'nam' is not defined
```

---

## 3. Orden de ejecución antes de cada commit

El equipo sigue siempre el mismo orden, para que el formateo no vuelva a introducir un problema que ESLint ya había detectado:

1. `npx eslint . --fix` → corrige lo que se pueda corregir automáticamente y expone lo que falta corregir a mano.
2. `npx prettier --write .` → formatea el resultado final.
3. Confirmar visualmente que no quedan advertencias de `eslint .` ni diferencias de `prettier --check .`.
4. Recién ahí se hace `git commit`.

```bash
npm run lint:fix && npm run format
```

> Regla obligatoria: ningún Pull Request se revisa si el pipeline de integración continua (CI) no pasa en verde con `eslint` y `prettier --check` ejecutados sobre el código del PR. Esto no reemplaza la revisión humana; solo garantiza que el revisor invierte su tiempo en la lógica y la arquitectura, no en discutir espacios o comillas.

---

## 4. Automatización recomendada (opcional pero sugerida)

Para que sea imposible olvidar este flujo, se recomienda instalar un *hook* de pre-commit con `husky` + `lint-staged`, de modo que Prettier y ESLint corran automáticamente sobre los archivos modificados al ejecutar `git commit`, sin depender de que cada persona lo recuerde.

```json
{
  "lint-staged": {
    "*.{ts,vue}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css}": ["prettier --write"]
  }
}
```