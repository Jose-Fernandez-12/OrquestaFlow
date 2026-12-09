# OrquestaFlow

OrquestaFlow es una plataforma visual integral para el diseno, ejecucion y orquestacion de flujos de trabajo (pipelines) de datos. Permite conectar nodos de manera interactiva en un lienzo drag-and-drop para ingerir datos de APIs y bases de datos, transformarlos mediante scripts o bifurcaciones condicionales, iterar registros y exportar resultados estructurados.

## Demo

![Demo de OrquestaFlow](docs/demo.gif)

El flujo del video recorre una lista de 6 tickets, los enruta por prioridad con un Switch dentro de un bucle For Each y exporta el resultado a CSV. Las ramas que la condicion no toma quedan marcadas como omitidas en el lienzo, y el avance nodo por nodo llega por WebSockets mientras la ejecucion corre. Antes y despues del lienzo el recorrido pasa por el dashboard, la lista de flujos, las conexiones a bases de datos, el programador por cron y el historial de ejecuciones.

Tambien disponible en [MP4](docs/demo.mp4).

---

## Funcionalidades Principales

### 1. Lienzo Interactivo y Catalogo de Nodos
Disena pipelines complejos uniendo bloques con dependencias calculadas automaticamente mediante un grafo dirigido (DAG):
- **Entrada y Disparadores:**
  - **Inicio (Start):** Punto de entrada estandar del flujo.
  - **Webhook Trigger:** Recepcion de eventos HTTP externos con token de autenticacion y esquema esperado.
  - **Temporizador (Timer):** Ejecucion con retardos o activaciones basadas en tiempo.
- **Consultas y Origenes de Datos:**
  - **Consulta SQL (Query):** Ejecucion contra SQL Server y SQLite local con deteccion de parametros dinamicos (`#param_nombre`), cancelacion en base de datos y formateador de sintaxis.
  - **Fuente de Datos (Data Source):** Unificador de multiples fuentes con combinaciones e inspeccion previa.
  - **Lista de Datos (Data List):** Carga y definicion de estructuras de datos estaticas o tabulares.
- **Red e Integraciones:**
  - **HTTP Request Unificado:** Peticiones GET, POST, PUT, DELETE, PATCH con autenticacion (Bearer, Basic, API Key), cabeceras personalizadas, parametros de consulta, politicas de reintento y extraccion de rutas JSON.
  - **OAuth2 Connector:** Flujos de autorizacion con intercambio de tokens, refresco y scopes configurables.
  - **Web Scraping:** Extraccion de contenido HTML y datos web sin requerir servicios externos pesados.
  - **Ejecutar script:** Corre un script de la seccion Scripts (Python o JS) dentro del flujo. Los argumentos se definen uno por fila (opcion + valor con `{{variables}}`; un valor vacio no se envia) y "Detectar del script" los lee del `argparse` del archivo. Una lista llega como `a,b,c` o como un argumento por elemento (`nargs="*"`). Los datos del nodo anterior pueden ir en un archivo temporal (`{{_inputFile}}` / `ORQUESTA_INPUT_FILE`) o por stdin; el JSON que el script escriba en `ORQUESTA_OUTPUT_FILE` o imprima al final queda en `{{nodo.data}}`, junto con `stdout`, `stderr` y `exitCode`. No tiene tiempo limite salvo que se indique en el nodo, y doble clic sobre el nodo abre su consola en vivo.
- **Logica, Bucles y Control de Flujo:**
  - **Bifurcacion Condicional (Conditional Branch):** Reglas logicas (AND/OR, comparadores numericos, texto y existencia) para enrutar los datos por caminos especificos.
  - **Bucles For Each y For Each End:** Iteracion de listas elemento por elemento con variables de contexto contextuales (`item`, `index`, `total`).
  - **Esperar nodo:** Retiene una rama hasta que terminen otros nodos elegidos, sin conectarlos; deja pasar los datos de su entrada y continua si un nodo esperado quedo omitido por una bifurcacion.
- **Transformacion e Inteligencia Artificial:**
  - **Transformacion JSON (JSON Transform):** Editor de scripts JavaScript con CodeMirror, templates rapidos, selector de variables y tiempo de ejecucion acotado (5 segundos).
  - **AI Chat Completion:** Integracion con modelos de lenguaje para enriquecimiento, clasificacion o generacion de contenido basado en prompts dinamicos.
- **Salida y Exportacion:**
  - **Exportacion a Excel (.xlsx):** Generacion de libros multi-hoja, mapeo y renombre de columnas, combinacion de tablas y estilos.
  - **Exportacion a CSV:** Salida plana para interoperabilidad con sistemas externos.

### 2. Panel de Propiedades e Inspectores Redisenados
- **Diseno Modular y Tokenizado:** Interfaz con pestanas de navegacion (Configuracion, Datos, Mapeo, Filtros) y esquema de colores estandarizado.
- **Mapeo Asistido de Datos:** Selectores visuales para vincular propiedades entre nodos aguas arriba (`MapSourceButton`, `NodeSourcePicker`, `JsonSelectorModal`).
- **Editor de Codigo Integrado:** Soporte para resaltado de sintaxis, variables insertables y validacion de esquemas en tiempo real.

### 3. Modo Depuracion (Debug Mode)
- **Ejecucion Paso a Paso:** Capacidad de pausar la ejecucion entre nodos, inspeccionar cargas utiles de entrada y salida, y controlar el flujo nodo por nodo.
- **Preflight de Peticiones:** Revision previa de parametros y URLs calculadas antes del disparo real hacia endpoints externos.
- **Visor de Contexto:** Monitoreo en vivo del estado y memoria de cada paso a traves de WebSockets.
- **Consola de scripts:** Antes de un nodo Ejecutar script, la pestana "Script" muestra el comando con cada argumento ya resuelto; al continuar, "Consola" muestra en vivo lo que imprime el script.

### 4. Portabilidad y Versionamiento
- **Exportacion a Python:** Convierte cualquier flujo en un paquete ZIP listo para produccion. El script principal se lee como el flujo (una funcion por nodo con el decorador `@node` y un `main()` donde los bucles son `for` y las bifurcaciones `if`); la mecanica comun vive en `orquesta_runtime.py`. Incluye `requirements.txt`, `.env.example` (los secretos nunca se escriben en el script), las consultas en `queries/`, las transformaciones en `transforms/` y los scripts de Web Scraping y Ejecutar script en `scripts/`. Soporta todos los tipos de nodo, reintentos y la opcion de continuar ante errores.
- **Importacion / Exportacion JSON:** Comparte o respalda definiciones completas de flujos, incluyendo consultas y conexiones asociadas.
- **Historial de Versiones:** Registro y recuperacion de versiones previas de cada flujo de trabajo.

### 5. Gestion Centralizada de Conexiones
- Administracion de credenciales para Microsoft SQL Server y SQLite local (motor WASM pure-JS via sql.js).
- Clasificacion de conexiones por apodo, grupo y region para evitar credenciales redundantes en cada flujo.
- La lista de conexiones y consultas se puede ocultar (se pliega hacia abajo) para dar todo el ancho al editor SQL; se recuerda por navegador.

### 6. Programador de Tareas (Scheduler)
- Automatizacion de ejecuciones en segundo plano con expresiones Cron estándar.
- Registro detallado de duracion, cantidad de registros procesados y estado (completado, fallido, cancelado).

### 7. Confiabilidad de la Ejecucion
- **Reintentos por nodo:** HTTP, Consulta SQL, Web Scraping, OAuth2 e IA pueden reintentar ante fallos transitorios (red, tiempo de espera, HTTP 408/429/5xx) con espera fija o que se duplica. Los nodos HTTP usan por defecto el valor global de Configuracion y reintentan cada peticion por separado.
- **Continuar si falla:** Un nodo puede fallar sin detener el flujo; su salida pasa a ser `{ error, failed: true }` y se marca en ambar en el lienzo.
- **Historial de ejecuciones:** Cada ejecucion (manual, debug, programada o por webhook) guarda su origen y el detalle por nodo: estado, duracion, veces que corrio dentro de un bucle, reintentos, registros y error. Incluye filtros, estadisticas y paginacion.

### 8. Productividad en el Editor
- **Deshacer / rehacer** (`Ctrl+Z`, `Ctrl+Y` / `Ctrl+Shift+Z`) y aviso de cambios sin guardar (`Ctrl+S` para guardar).
- **Copiar, pegar y duplicar nodos** (`Ctrl+C`, `Ctrl+V`, `Ctrl+D`), tambien entre flujos; las referencias `{{nodo...}}` dentro del grupo copiado se actualizan a las copias.
- **Busqueda de nodos** en el lienzo (`Ctrl+K`).
- **Revision antes de ejecutar:** marca en el lienzo los nodos con configuracion incompleta o referencias a nodos inexistentes y avisa antes de ejecutar un flujo con errores.
- **Probar un nodo:** ejecuta solo el nodo seleccionado con los resultados de la ultima ejecucion de los nodos anteriores.
- **Notas:** bloques de texto para documentar partes del flujo (no se ejecutan; aparecen en el README de la exportacion a Python).

---

## Arquitectura y Tecnologias

### Frontend
- **Framework:** React 19 con TypeScript
- **Empaquetador y Servidor:** Vite
- **Lienzo de Nodos:** @xyflow/react (React Flow)
- **Estado Global:** Redux Toolkit
- **Estilos:** TailwindCSS con sistema de tokens semanticos
- **Componentes Base:** Radix UI primitives, Lucide Icons
- **Editores de Codigo:** CodeMirror, sql-formatter

### Backend
- **Servidor y API:** Fastify 5
- **Tiempo Real:** Socket.io
- **Base de Datos Local:** sql.js (SQLite basado en WebAssembly)
- **Conectores:** mssql (SQL Server), alasql
- **Archivos y Reportes:** ExcelJS, JSZip
- **Automatizacion:** node-cron, cron-parser

---

## Requisitos Previos

- **Node.js:** version 20 o superior (probado en Node.js v24).
- **npm:** version 10 o superior.

---

## Instalacion y Ejecucion

### 1. Clonar el repositorio
```bash
git clone https://github.com/Jose-Fernandez-12/OrquestaFlow.git
cd OrquestaFlow
```

### 2. Instalar dependencias
Para instalar las dependencias de la raiz, backend y frontend en un solo paso:
```bash
npm run install:all
```

O de forma manual:
```bash
npm install
npm --prefix backend install
npm --prefix frontend install
```

### 2b. Preparar Python para los scripts (opcional)
Solo hace falta si vas a ejecutar scripts Python (seccion Scripts o nodos Web Scraping y Ejecutar script). No necesitas tener Python instalado: el comando descarga [uv](https://docs.astral.sh/uv/), instala un Python portatil y crea el entorno compartido, todo dentro de `backend/.runtime/` (ignorado por git, sin permisos de administrador):
```bash
npm run python:setup    # o: npm run setup (dependencias de npm + Python en un paso)
npm run python:status   # muestra que hay instalado
```
Tambien puede hacerse desde la seccion **Scripts** (boton «Preparar entorno base»).

- **Dependencias de cada script:** se gestionan en la pestaña *Dependencias* del script y se guardan en su cabecera (estandar PEP 723), asi viajan con el archivo:
  ```python
  # /// script
  # dependencies = ["pandas>=2.2", "openpyxl"]
  # ///
  ```
- **Entorno compartido o propio:** al preparar un script, uv comprueba si sus paquetes encajan en el entorno compartido. Si ya estan o solo hay que agregar paquetes nuevos, usa el compartido. Si alguna version fija cambiaria la que usan otros scripts (o pide otra version de Python), recibe su propio entorno en `backend/.runtime/envs/`. uv reutiliza las descargas entre entornos.
- **Paquetes base:** `backend/python-requirements.txt` (versionado) lista los que se instalan siempre en el compartido; se gestionan en Scripts → *Gestionar*.
- **Orden de eleccion del interprete:** `PYTHON_PATH` → entorno propio del script → entorno compartido → Python del sistema.
- Los scripts `.js` se ejecutan con Node y no usan este entorno.

### 3. Iniciar el entorno de desarrollo
Ejecuta ambos servicios en paralelo desde la raiz:
```bash
npm run dev
```

El proyecto estara disponible en:
- **Frontend (Aplicacion Web):** [http://localhost:5173](http://localhost:5173)
- **Backend (API Fastify):** [http://localhost:3001](http://localhost:3001) (Health check: `/api/health`)

### 3b. Acceso, claves y datos
- **Desde este equipo** OrquestaFlow abre sin pedir nada. **Desde otro equipo de la red** (`http://<ip-del-servidor>:5173`) pide una vez la clave de acceso, que se ve en *Configuracion → General* del equipo servidor y se guarda en `backend/data/access-token`. Para fijarla tu, define `ORQUESTA_ACCESS_TOKEN` en `backend/.env`.
- La API solo atiende paginas servidas con los nombres de este equipo (localhost, su nombre o sus IP). Si entras con otro nombre (un alias DNS o un proxy), añadelo a `ORQUESTA_ALLOWED_HOSTS` (separados por comas).
- Las contraseñas de las conexiones SQL Server se guardan cifradas con la clave de `backend/data/secret.key` (o `ORQUESTA_SECRET_KEY`). **Una copia de seguridad de `orquesta.sqlite` debe incluir `secret.key`**: sin ella las contraseñas guardadas no se pueden leer y hay que volver a escribirlas.
- El historial de ejecuciones se guarda completo salvo que elijas un periodo en *Configuracion → General → Historial de ejecuciones* (se recomiendan 90 dias); con un periodo elegido la ultima ejecucion de cada flujo, script y consulta se conserva siempre. De las consultas se guarda el numero de filas, no las filas.
- Los secretos escritos dentro de los nodos (tokens, claves de API, secretos de webhook) se guardan cifrados con la misma clave, tambien en las versiones guardadas del flujo. Para no escribirlos en cada nodo, usa *Configuracion → Credenciales*.
- Detras de un proxy inverso las peticiones parecen venir de este equipo: las que traen cabeceras de reenvio (`X-Forwarded-For`, `Forwarded`…) siempre piden la clave. Si tu proxy no las añade, define `ORQUESTA_REQUIRE_ACCESS_TOKEN=true` para pedirla siempre. La clave solo se muestra en la propia aplicacion (puertos 5173 y 4173; otros en `ORQUESTA_FRONTEND_PORTS`).

### 4. Pruebas automatizadas
Las pruebas usan [Vitest](https://vitest.dev). Las del motor corren contra una base SQLite en memoria (`ORQUESTA_DB_PATH=:memory:`), nunca contra `backend/data/orquesta.sqlite`.
```bash
npm test                    # backend y frontend
npm --prefix backend test   # motor DAG, reintentos, historial, grafo, scripts y exportador a Python
npm --prefix frontend test  # historial del lienzo, portapapeles, validacion del flujo y argumentos de scripts
```

---

## Estructura del Proyecto

```text
orquestaFlow/
├── backend/
│   ├── src/
│   │   ├── db/          # Base de datos sql.js, esquemas y migraciones
│   │   ├── engine/      # Motor DAG, ejecutor de nodos, transpilador Python y scheduler
│   │   ├── routes/      # Endpoints REST (flows, queries, connections, export, etc.)
│   │   └── server.ts    # Servidor Fastify y WebSockets
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/  # Lienzo, nodos, inspectores modulares y dialogos
│   │   ├── lib/         # Utilidades de red, exportacion e importacion
│   │   ├── store/       # Slices de Redux (flows, queries, connections, ui, etc.)
│   │   └── App.tsx      # Enrutamiento y vistas principales
│   └── package.json
└── package.json         # Scripts de orquestacion local y devDependencies
```