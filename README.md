# Presupuesto

Aplicación web de control de presupuesto personal hecha con **Angular 12**. Permite definir un monto inicial, registrar gastos y ver en tiempo real cuánto presupuesto queda, con avisos visuales según el porcentaje consumido.

Los datos viven solo en memoria durante la sesión del navegador (no hay backend ni persistencia).

---

## Características

- Definir un presupuesto inicial (debe ser mayor a cero).
- Registrar gastos con nombre y cantidad.
- Validaciones:
  - presupuesto > 0
  - nombre del gasto obligatorio
  - cantidad del gasto > 0
  - el gasto no puede superar el restante disponible
- Listado dinámico de gastos agregados.
- Indicadores de **presupuesto** y **restante**.
- Colores de alerta del restante:
  - verde/secundario: restante ≥ 50 % del presupuesto
  - amarillo (`warning`): restante < 50 %
  - rojo (`danger`): restante < 25 %
- Protección de ruta: si no hay presupuesto cargado, `/gastos` redirige a `/ingresarPresupuesto`.

---

## Stack tecnológico

| Tecnología | Versión / detalle |
|---|---|
| Angular | ~12.2 |
| TypeScript | ~4.3 |
| RxJS | ~6.6 (`Subject` / `Observable` para propagar gastos) |
| Forms | `FormsModule` (template-driven / `ngModel`) |
| UI | Bootstrap 5.1.3 (CDN) + tipografía Montserrat |
| Build | Angular CLI 12.2.7 (Webpack) |
| Tests | Karma + Jasmine |

---

## Flujo de la aplicación

```text
/  ──redirect──►  /ingresarPresupuesto  ──ACEPTAR──►  /gastos
                                                       │
                         ┌─────────────────────────────┴─────────────────────────────┐
                         │  Ingresar gasto          │  Listado + presupuesto/restante │
                         └──────────────────────────┴─────────────────────────────────┘
```

1. El usuario entra e indica el presupuesto.
2. Se guarda en `PresupuestoService` (`presupuesto` y `restante`) y navega a `/gastos`.
3. Cada gasto válido se publica por un `Subject`; el listado se suscribe, actualiza el restante y muestra el ítem.
4. Si se recarga la página, el estado se pierde y vuelve a pedir presupuesto.

---

## Estructura del proyecto

```text
src/
├── app/
│   ├── app.component.*
│   ├── app.module.ts
│   ├── app-routing.module.ts
│   ├── components/
│   │   ├── ingresar-presupuesto/     # Pantalla inicial: monto del presupuesto
│   │   └── gastos/
│   │       ├── gastos.component.*    # Contenedor (layout en dos columnas)
│   │       ├── ingresar-gasto/       # Formulario de nuevo gasto
│   │       └── listar-gasto/         # Resumen + lista de gastos
│   └── services/
│       └── presupuesto.service.ts    # Estado compartido + stream de gastos
├── environments/
├── index.html                        # Bootstrap + Google Fonts
├── main.ts
├── polyfills.ts
└── styles.css
```

### Rutas (`app-routing.module.ts`)

| Ruta | Componente | Descripción |
|---|---|---|
| `''` | redirect | Redirige a `/ingresarPresupuesto` |
| `/ingresarPresupuesto` | `IngresarPresupuestoComponent` | Captura el presupuesto inicial |
| `/gastos` | `GastosComponent` | Gestión de gastos (requiere presupuesto > 0) |
| `**` | redirect | Cualquier ruta desconocida → `/ingresarPresupuesto` |

### Servicio central (`PresupuestoService`)

- `presupuesto` / `restante`: estado numérico en memoria.
- `agregarGasto(gasto)`: descuenta del restante y emite el gasto por `gastos$`.
- `getGastos()`: expone el stream como `Observable` para que `ListarGastoComponent` se suscriba (y se desuscriba en `ngOnDestroy`).

---

## Requisitos

- **Node.js** compatible con Angular 12 (recomendado: **Node 14.x o 16.x**).
- **npm** (incluido con Node).

> Node 18+ / 24 suele fallar con este proyecto (OpenSSL legacy y/o `http_parser` en el stack de `ng serve`). Si tu máquina usa una versión moderna, usa un version manager (`nvm-windows`, `fnm`, etc.) o un entorno con Node 14/16 para desarrollo local.

---

## Instalación y ejecución

```bash
# 1. Clonar o abrir el proyecto
cd presupuesto

# 2. Instalar dependencias
npm install

# Si aparecen conflictos de peer dependencies en árboles antiguos:
# npm install --legacy-peer-deps

# 3. Servidor de desarrollo
npm start
# equivalente: ng serve
```

Abre [http://localhost:4200/](http://localhost:4200/). La app recarga al cambiar el código fuente.

### Otros scripts (`package.json`)

| Script | Comando | Uso |
|---|---|---|
| `npm start` | `ng serve` | Desarrollo local |
| `npm run build` | `ng build` | Build de producción → `dist/presupuesto/` |
| `npm run watch` | `ng build --watch --configuration development` | Build continuo en modo desarrollo |
| `npm test` | `ng test` | Unit tests con Karma |

### Build de producción

```bash
npm run build
```

Los artefactos quedan en `dist/presupuesto/`. La configuración por defecto de `angular.json` usa el profile `production` (optimización, hashing de archivos, etc.).

---

## Cómo usar la app

1. En **Ingrese Presupuesto**, escribe un monto mayor a 0 y pulsa **ACEPTAR**.
2. En **Gastos**:
   - izquierda: nombre (ej. `Comida`) y cantidad → **AGREGAR GASTO**
   - derecha: presupuesto total, restante (con color según consumo) y listado
3. Si el gasto supera el restante o los campos son inválidos, verás un mensaje de error en pantalla.

---

## Notas de diseño / UX

- UI basada en cards de Bootstrap, tipografía Montserrat y layout responsive (columnas en desktop).
- No hay autenticación ni almacenamiento local (`localStorage` / backend).
- Ideal como práctica de Angular: routing, servicios, RxJS `Subject`, formularios template-driven y composición de componentes.

---

## Generado con

Proyecto generado con [Angular CLI](https://github.com/angular/angular-cli) **12.2.7**.

Ayuda del CLI: `ng help` o la [documentación oficial del Angular CLI](https://angular.io/cli).
