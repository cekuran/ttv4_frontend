# TaskTime frontend

Aplicación de una sola página en un único archivo, [index.html](index.html). CSS, HTML y JS viven juntos; sin build, bundler ni transpiler: lo que se commitea es lo que se sirve. Dependencias externas por CDN: [D3 v7](https://d3js.org/) (gráficas), Google Fonts y Material Icons.

```
index.html → API_URL (proxy Cloudflare) → backend (Apps Script) → Google Sheets
```

## Pantallas

Tres bloques hermanos dentro de `<body>`:

- **Setup** (`#setup-screen`): primera vez, cuando `ping` responde `ok: false`. Pide el ID de la hoja maestra y las credenciales del admin (`configurarSpreadsheetMaestro`).
- **Login** (`#login-screen`): admite autocompletado y permite mostrar u ocultar la contraseña. Durante el acceso muestra el progreso y bloquea envíos duplicados. Si falla, anuncia el error en el formulario. Se oculta cuando hay un token válido en `localStorage`.
- **App**: navegación con las vistas `Dashboard`, `Tasks`, `Notas`, `Logs`, `Stats`, `Recurrentes` (rutinas) y `Admin` (solo visible si `rol === 'admin'`; en móvil se abre desde el menú del avatar, en escritorio desde la barra lateral o el mismo menú). Además existen `Mi cuenta` y `no-hojas` (usuario sin hoja vinculada, a la espera del admin).

**Tasks** muestra una cuadrícula adaptable: cada tarjeta identifica su etiqueta por nombre y color y mantiene el orden manual. En **Notas** se pueden crear notas Markdown, vincularlas a varios elementos o dejarlas sin vínculos. La vista tiene buscador (título, contenido y nombre del vínculo), filtros por tipo (tareas, subtareas, recurrentes o sin vínculos) con un selector del elemento concreto, y tarjetas con el color de la etiqueta del vínculo. Los vínculos llevan al elemento correspondiente. En **Tasks** cada tarjeta tiene un desplegable **Notas** y la sesión activa (tarjeta del dashboard y modal) muestra un panel con las notas de la tarea y sus subtareas: se despliegan en línea y se pueden editar, eliminar o añadir (ya vinculadas) sin salir de la vista; **Ver en Notas** abre la vista filtrada. El botón de notas de una subtarea o recurrente abre el editor si aún no tiene notas, o resalta sus notas en el panel. El botón flotante incluye la acción **Nota**, que abre el editor y previncula la tarea del timer activo (o el elemento filtrado en Notas). El selector de vínculos del editor busca sin distinguir tildes (varias palabras, también por tarea padre, etiqueta o periodo), filtra por tipo y por estado (pendientes —por defecto—, completadas o todas), agrupa resultados y muestra los vínculos elegidos como chips; Enter vincula el primer resultado. El editor avisa de cambios sin guardar al cerrar (Esc, ✕, Cancelar o clic fuera), guarda con Ctrl/Cmd+Enter, valida título y contenido en línea y en móvil se abre a pantalla completa. Cada tipo tiene su icono y color: tarea `task_alt` (primary), subtarea `subdirectory_arrow_right` (secondary) y recurrente `event_repeat` (tertiary); el color de la etiqueta se mantiene como borde. Publica primero la versión del backend que incluye `Notes`.

## Configuración

- **`API_URL`** (`const API_URL = '...'`, sección `==== Backend API ====`): URL del **proxy** de Cloudflare, no del backend directo. [../tools/Set-ApiDeployment.ps1](../tools/Set-ApiDeployment.ps1) la reescribe (opciones 1, 5 u 8). Para desarrollo local usar `http://127.0.0.1:8787` (proxy con `npm run dev`).
- **Sesión** en `localStorage`:
  - `tasktime_auth_token`: token emitido por `loginUsuario`; se envía en el cuerpo de cada petición.
  - `tasktime_session`: datos de la sesión (usuario, rol, hoja activa).
- Un error `No autenticado` limpia ambas claves automáticamente.

## Llamadas a la API

```js
const tasks = await call('getTasks');
```

- `call(fn, ...args)` → `rawCall` hace `POST` a `API_URL` con `{ action, args, token }` y `Content-Type: text/plain;charset=utf-8` (Apps Script rechaza `application/json`).
- Respuesta `{ ok, data }` o `{ ok: false, error }`; los errores se lanzan como `Error` con `serverError = true`.
- `bootstrap`, `getRoutineStatus`, `getDailyRoutineWeekStatus` y `adminOverview` deduplican peticiones idénticas en vuelo (`DEDUPE_ACTIONS`).
- Cold-start de Apps Script: ante un `504` del proxy se reintenta hasta 2 veces (esperas de 30 s y 15 s).

## Ejecutar en local

```bash
python -m http.server 8000 -d frontend
# abrir http://localhost:8000
```

No abrir `index.html` con `file://`: el `fetch` desde origen nulo es bloqueado. Alternativa: opción 4 de `Set-ApiDeployment.ps1`, que elige un puerto libre entre 8000 y 8099.

## Despliegue

Se publica en Netlify. Recomendado, desde la raíz del repo:

```powershell
pwsh ./tools/Set-ApiDeployment.ps1   # opción 6: deploy del frontend en Netlify
```

Manual, desde la raíz del repo:

```bash
netlify deploy --dir frontend --no-build --prod
```

`.netlifyignore` excluye `.git`, `.gitignore`, `*.bak` y `*.md` del deploy. La URL publicada se registra en [../release_info.txt](../release_info.txt) (`[netlify]`).

## Convenciones

- Estado en un único objeto `state`; las mutaciones pasan por pequeñas funciones de render, sin framework. Los arrays `state.tasks` / `state.labels` se reemplazan (no se mutan) para que los índices `taskById` / `labelById` se reconstruyan.
- No añadir paso de build ni dependencias de npm.
- Las acciones del backend se consumen con `call('accion', ...)`; ver [../backend/README.md](../backend/README.md).

## Estructura

```
frontend/
├── index.html        # la app completa
├── .netlifyignore    # archivos excluidos del deploy
└── .gitignore
```
