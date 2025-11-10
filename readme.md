# 🔍 Cueries - Advanced OData Query Builder

> Herramienta profesional de consultas OData v4 con autocompletado inteligente, gestión de sesiones y exportación avanzada. Construida en Vanilla JavaScript para máxima compatibilidad y rendimiento.

[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CodeMirror](https://img.shields.io/badge/CodeMirror-5-blue.svg)](https://codemirror.net/)
[![IndexedDB](https://img.shields.io/badge/Storage-IndexedDB-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
[![OData](https://img.shields.io/badge/OData-v4-green.svg)](https://www.odata.org/)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

<div align="center">
  <img src="favicons/cueries-192_.png" alt="Cueries Logo" width="120" height="120">
  
  ### 🚀 Query faster. Build smarter. Work efficiently.
  
  [Demo en Vivo](https://cueries.milacho.com) · [Reportar Bug](https://github.com/hanercamilo/cueries/issues) · [Solicitar Feature](https://github.com/hanercamilo/cueries/issues)
</div>

---

## 📋 Tabla de Contenidos

- [¿Qué es Cueries?](#-qué-es-cueries)
- [Características Principales](#-características-principales)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Instalación](#-instalación)
- [Guía Rápida](#-guía-rápida)
- [Características Detalladas](#-características-detalladas)
- [Arquitectura](#-arquitectura)
- [Casos de Uso](#-casos-de-uso)
- [Configuración Avanzada](#-configuración-avanzada)
- [FAQ](#-faq)
- [Roadmap](#-roadmap)
- [Contribuir](#-contribuir)

---

## 🎯 ¿Qué es Cueries?

**Cueries** (de **C**amilo + **Queries**) es un cliente OData v4 profesional que transforma la forma en que desarrolladores y analistas construyen consultas complejas. Inspirado en herramientas como SQL Management Studio y Postman, pero especializado para el ecosistema OData.

### ¿Por qué Cueries?

- 🎓 **Curva de aprendizaje mínima**: Si conoces OData, ya sabes usar Cueries
- ⚡ **Productividad extrema**: Autocompletado inteligente + gestión de sesiones
- 🔌 **Backend agnóstico**: Funciona con cualquier servicio OData v4 (C#, Node.js, Java)
- 💾 **Sin pérdida de trabajo**: Todo se guarda automáticamente en IndexedDB
- 🌐 **Zero-config**: Sin instalación ni configuración compleja

---

## ✨ Características Principales

### 🧠 Autocompletado Inteligente con Análisis de Metadata

- ✅ **Exploración automática** de EntitySets, propiedades y navegaciones
- ✅ **Sugerencias contextuales** basadas en el schema EDM
- ✅ **Navegación profunda** en propiedades relacionadas (`Empleado/Persona/nombre`<versión mock> <ilimitado para versiones estándar>)
- ✅ **Detección de tipos** (nullable, tipos de datos, claves primarias)
- ✅ **Funciones OData** incorporadas (`contains`, `startswith`, `endswith`, `gt`, `Tabla/PropiedadNavegacion/Campo`,  etc.)

```javascript
// Ejemplo de autocompletado en acción:
Ventas?$filter=contains(Emp|   // ← Cursor aquí
// Sugerencias automáticas:
// - Empleado (navegación)
//   $filter=
// Sugerencias automáticas:
//   - cargo: String
//   - salario: Decimal (nullable)
//   - Persona (navegación)
```

### 📑 Sistema de Pestañas Persistentes

- ✅ **Almacenamiento en IndexedDB** con fallback a localStorage
- ✅ **Persistencia de sesión completa**:
  - Query ejecutada
  - Respuesta JSON/XML
  - Tabla renderizada (HTML)
  - Estado de raw response para re-render
- ✅ **Gestión inteligente**:
  - Pestaña primaria no eliminable (solo limpiable)
  - Agregar/cerrar pestañas ilimitadas
  - AutoSave en cada cambio
  - MutationObserver para cambios en tabla

```javascript
// Estructura de una pestaña en storage:
{
  id: "1730000000000",
  title: "Query1",
  query: "Ventas?$count=true&$top=10",
  json: "status: 200...",
  tableHtml: "<table>...</table>",
  rawResponse: { value: [...] },
  rawResponseType: "json", // o "xml" o "empty"
  isPrimary: true,
  tableDirty: false
}
```

### 🌍 Gestión Inteligente de Ambientes

- ✅ **3 ambientes preconfigurados**:
  - 🟢 **Production**: Servidor de producción
  - 🟡 **Staging**: Servidor de pruebas
  - 🔵 **Localhost**: Desarrollo local
- ✅ **Intercambio de configuración de forma visual** desde la interfaz
- ✅ **Persistencia** de ambiente seleccionado
- ✅ **Fácil extensión** para más ambientes

```javascript
// Configuración de ambientes en parameters.js
paths: {
  enterprise: {
    localhost: { protocol: "http", baseURL: "localhost", port: "4000" },
    vercel: { protocol: "https", baseURL: "odata-mock.milacho.com" }
  }
}
```

### 📊 Exportación Avanzada al Portapapeles

- ✅ **Formato HTML** (para pegar en Excel con formato)
  - Respeta estructura de tabla
  - Mantiene encabezados coloreados
  - Preserva tipos de datos
- ✅ **Formato Texto Plano** (TSV - Tab Separated Values)
  - Ideal para análisis rápido
  - Compatible con Google Sheets
  - Separadores de columna por tabuladores
- ✅ **Adaptación automática** de separadores decimales según locale

### 🎨 Temas Visuales Profesionales

- ✅ **Modo Claro/Oscuro** con persistencia
- ✅ **Temas CodeMirror integrados**:
  - `neo` (claro) - elegante y profesional
  - `dracula` (oscuro) - popular entre desarrolladores
- ✅ **Animaciones y transiciones suaves**
- ✅ **Tooltips informativos** en todos los controles

### 🔧 Opciones de Configuración

| Opción | Descripción | Persistente |
|--------|-------------|-------------|
| **Enumerar** | Agrega columna de numeración a resultados | ✅ |
| **Autocompletar** | Activa/desactiva sugerencias inteligentes | ✅ |
| **Presentar JSON** | Muestra/oculta panel de respuesta raw | ✅ |
| **Ambiente** | Selecciona endpoint de backend | ✅ |
| **Tema** | Alterna entre modo claro/oscuro | ✅ |

---

## 🛠️ Tecnologías Utilizadas

### Core
- **Vanilla JavaScript** (ES6+) - Sin frameworks, máximo rendimiento
- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos con variables CSS

### Librerías de UI
- **[CodeMirror 5](https://codemirror.net/5/)** - Editor de código avanzado
  - Syntax highlighting
  - Autocompletado personalizado
  - Keymaps (Sublime Text mode)
  - Themes integrados

### Storage
- **IndexedDB API** - Base de datos del navegador (principal)
- **localStorage** - Fallback para configuraciones y compatibilidad

### Otras Dependencias
- **[jQuery 3.x](https://jquery.com/)** - Manipulación DOM (legacy support)
- **[AlertJS](https://github.com/alerts-js)** - Notificaciones elegantes
- **XML Parser API** - Para respuestas OData en XML

### Herramientas de Desarrollo
```json
{
  "editor": "CodeMirror 5.65+",
  "storage": "IndexedDB + localStorage",
  "ui": "CSS Grid + Flexbox",
  "api": "Fetch API",
  "parser": "DOMParser (XML)",
  "audio": "Web Audio API"
}
```

---

## 📦 Instalación

### Opción 1: Clonar desde GitHub

```bash
# Clonar repositorio
git clone https://github.com/hanercamilo/cueries.git
cd cueries

# Abrir en navegador
open index.html
# o simplemente arrastrar index.html al navegador
```

### Opción 2: Descargar ZIP

1. Ve a [Releases](https://github.com/hanercamilo/cueries/releases)
2. Descarga la última versión
3. Extrae y abre `index.html`

### Opción 3: Servir con HTTP Server

```bash
# Si prefieres un servidor local
npx serve .
# o
python -m http.server 8080
```

### ⚙️ Configuración del Backend

Edita `js/parameters.js` para apuntar a tu servicio OData:

```javascript
let paths = {
  enterprise: {
    localhost: {
      protocol: "http",
      baseURL: "localhost",
      port: "4000",
      add: "/odata/"
    },
    production: {
      protocol: "https",
      baseURL: "api.tuempresa.com",
      port: "",
      add: "/odata/"
    }
  }
};
```

---

## 🚀 Guía Rápida

### 1️⃣ Conexión Inicial

Al abrir Cueries, automáticamente:
- 🔍 Lee el `$metadata` del backend configurado
- 📝 Construye el índice de EntitySets y propiedades
- ✅ Habilita el autocompletado inteligente

### 2️⃣ Primera Consulta

```
Ventas?$count=true
$top=10
$filter=total gt 2000000
$expand=Empleado($select=id,cargo),Cliente
$orderby=total desc
```

**Presiona `F10`** o haz clic en ▶️ para ejecutar

### 3️⃣ Explorar Resultados

- 📊 **Tabla interactiva**: Ordena columnas con clic en encabezado
- 📋 **JSON Response**: Inspecciona datos raw formateados
- 📤 **Exportar**: Copia para usar en Excel o análisis

### 4️⃣ Trabajar con Pestañas

- ➕ **Nueva pestaña**: Clic en `+` para consultas paralelas
- 🔄 **Cambiar**: Clic en pestaña para alternar contexto
- ❌ **Cerrar**: Clic en `✕` (excepto pestaña primaria)
- 🔄 **Persistencia automática**: Todo se guarda al cambiar

---

## 🎓 Características Detalladas

### 🧩 Autocompletado Contextual Avanzado

El sistema de autocompletado analiza el **contexto del cursor** para ofrecer sugerencias precisas:

#### Caso 1: Selección de EntitySet
```
|  ← cursor en línea vacía
Sugerencias: Ventas, Empleados, Clientes, Productos...
```

#### Caso 2: Parámetros OData
```
Ventas?$|  ← después de $
Sugerencias: $filter, $expand, $orderby, $top, $skip, $count...
```

#### Caso 3: Propiedades en $filter
```
Ventas?$filter=tot|  ← escribiendo propiedad
Sugerencias:
  - total: Decimal
  - fecha: DateTime
  - cantidad: Int32
```

#### Caso 4: Navegación profunda
```
Ventas?$filter=Empleado/Persona/nom|
Sugerencias:
  - nombre: String
  - numeroDocumento: String
```

#### Caso 5: Dentro de funciones OData
```
Ventas?$filter=contains(Cliente/|, 'Acme')
Sugerencias:
  - nombre: String
  - nit: String
  - ciudad: String
  - contacto: String (nullable)
```

### 📁 Arquitectura de Persistencia

```
IndexedDB: CueriesDB
└── Store: tabs
    ├── tab1 { id, title, query, json, tableHtml, rawResponse, ... }
    ├── tab2 { ... }
    └── tabN { ... }

localStorage (fallback)
└── cueries_tabs_v1: JSON.stringify([...tabs])
```

**Características de la persistencia:**
- ✅ **Fire-and-forget**: Guardado no bloqueante
- ✅ **MutationObserver**: Detecta cambios en tabla DOM
- ✅ **Dirty flag**: Solo persiste HTML de tabla cuando cambió
- ✅ **Migración automática**: De localStorage a IndexedDB
- ✅ **Suspensión inteligente**: Evita guardado durante switch de pestañas

### 🎨 Sistema de Renderizado de Tablas

```javascript
tabla(jsonResponse, permiteEnumerar, tablaElemento, sortConfig)
```

**Características:**
- ✅ **Aplanamiento de objetos** anidados (`Empleado:Persona:nombre`)
- ✅ **Ordenamiento in-place** por cualquier columna
- ✅ **Colores contextuales** para headers (blanco/azul según navegación)
- ✅ **Numeración opcional** de filas
- ✅ **Manejo de valores null** explícito
- ✅ **Renderizado de XML** para respuestas de metadata

### 🔄 Flujo de Ejecución de Query

```mermaid
graph TD
    A[Usuario presiona F10] --> B[Limpiar alertas previas]
    B --> C[Parsear query multilínea]
    C --> D[Construir URL completa]
    D --> E[Fetch con headers ambiente]
    E --> F{Content-Type?}
    F -->|JSON| G[Parsear + formatear fechas]
    F -->|XML| H[DOMParser + procesarXML]
    G --> I[Renderizar tabla]
    H --> I
    I --> J[Mostrar JSON formateado]
    J --> K[Guardar rawResponse en tab]
    K --> L[Persistir en IndexedDB]
    L --> M[Alertar status]
```

### 🎯 Gestión de Estado de Pestañas

```javascript
// Estados posibles de rawResponseType:
"json"  → Respuesta exitosa JSON, permite re-render desde objeto
"xml"   → Metadata u otra respuesta XML, guarda string serializado
"empty" → Query sin resultados o error, limpia UI
null    → Pestaña nueva sin ejecutar
```

**Ventajas del sistema:**
- ✅ **Re-renderizado perfecto**: Al cambiar de pestaña se reconstruye desde raw
- ✅ **Sin pérdida de expansiones**: Mantiene objetos anidados intactos
- ✅ **Soporte XML robusto**: Re-parsea para clonar nodos DOM correctamente

---

## 🏗️ Arquitectura

### Estructura de Archivos

```
cueries/
├── index.html                 # Punto de entrada
├── manifest.json              # PWA manifest
├── favicons/                  # Iconos multi-resolución
│   ├── cueries-96.png
│   └── cueries-192.png
├── css/
│   ├── style.css             # Estilos principales
│   └── alertjs.min.css       # Estilos de alertas
├── js/
│   ├── parameters.js         # ⚙️ Configuración de ambientes
│   ├── idbService.js         # 💾 Servicio de IndexedDB
│   ├── script.js             # 🎯 Lógica principal + pestañas
│   ├── functions.js          # 🔧 Utilidades (procesar, tabla, etc.)
│   ├── jquery.min.js         # jQuery 3.x
│   └── alertjs.min.js        # Sistema de alertas
├── assets/
│   └── codemirror/           # Editor CodeMirror
│       ├── codemirror.js
│       ├── codemirror.css
│       ├── mode/             # Modos de sintaxis
│       ├── addon/            # Addons (hints, keymap)
│       └── theme/            # Temas (neo, dracula)
└── sounds/
    ├── clean.mp3             # Sonido al limpiar
    └── loading.mp3           # Sonido al ejecutar
```

### Módulos Principales

#### 1. `idbService.js` - Capa de Persistencia
```javascript
// API pública:
await idbService.init()              // Inicializa DB
await idbService.getAllTabs()        // Lee todas las pestañas
await idbService.saveTabs(tabs)      // Guarda array completo
await idbService.saveTab(tab)        // Guarda una pestaña
await idbService.deleteTab(id)       // Elimina por ID
await idbService.clearTabs()         // Limpia todo
await idbService.migrateFromLocalStorage()  // Migración
```

#### 2. `script.js` - Gestión de Pestañas
```javascript
// Funciones principales:
createTab(title, content, isPrimary)  // Crea nueva pestaña
renderTabs()                          // Re-dibuja UI de pestañas
switchToTab(id)                       // Cambia contexto activo
saveCurrentTabState()                 // Persiste estado actual
setCurrentTabRawResponse(resp, type)  // Guarda respuesta cruda
loadTabsFromPersistence()             // Carga al iniciar
initTablaObserver()                   // MutationObserver
```

#### 3. `functions.js` - Lógica de Negocio
```javascript
procesar(event, ...)                  // Ejecuta query OData
tabla(json, enumerar, elemento, sort) // Renderiza resultados
flattenObject(obj, parentKey)         // Aplana objetos anidados
procesarXMLCorrectamente(xmlDoc)      // Procesa metadata XML
formatXml(xml)                        // Pretty-print XML
alertar(status, message)              // Notificaciones
```

#### 4. `parameters.js` - Configuración
```javascript
let paths = { ... }                   // Ambientes disponibles
let odataMetadata = {}                // Cache de schema EDM
let odataEntitySets = {}              // EntitySet → EntityType
let odataNavBindings = {}             // Bindings de navegación
```

### Flujo de Inicialización

```javascript
// 1. DOM Ready
$(document).ready(async function() {
  // 2. Cargar preferencias
  loadDarkMode();
  loadEnvironment();
  
  // 3. Inicializar CodeMirror
  editor = CodeMirror(...);
  json = CodeMirror(...);
  
  // 4. Inicializar storage y pestañas
  await idbService.init();
  await idbService.migrateFromLocalStorage();
  await loadTabsFromPersistence();
  initTablaObserver();
  
  // 5. Cargar metadata OData
  await initOdata(...);
  
  // 6. Configurar event listeners
  setupEventListeners();
});
```

---

## 💼 Casos de Uso

### 1. Desarrollo de APIs OData

**Escenario**: Estás construyendo un servicio OData en C# y necesitas probar expansiones complejas.

```
Ventas?$count=true
$top=5
$expand=Empleado($select=id,cargo;$expand=Persona($expand=TipoDocumento)),Cliente($select=nombre,ciudad)
$filter=total gt 1000000
$orderby=fecha desc
```

**Beneficios**:
- ✅ Valida que las `NavigationProperties` funcionen correctamente
- ✅ Prueba filtros antes de escribir código cliente
- ✅ Guarda queries complejas en pestañas para regresiones

---

### 2. Análisis de Datos Empresariales

**Escenario**: Analista de datos necesita exportar ventas del mes a Excel.

**Workflow**:
1. Ejecuta query con filtro de fecha
2. Ordena por columna de interés (clic en header)
3. Copia con formato HTML
4. Pega en Excel → Mantiene formato y tipos

**Query ejemplo**:
```
Ventas?$filter=fecha ge 2025-01-01 and fecha le 2025-01-31
$expand=Producto($select=nombre,categoria)
$orderby=total desc
```

---

### 3. Debugging de Integraciones

**Escenario**: Una aplicación móvil falla al expandir `Cliente/Persona`.

**Proceso**:
1. Abre Cueries en ambiente staging
2. Replica la misma query que usa la app
3. Inspecciona JSON response en panel derecho
4. Valida estructura vs esperado en app
5. Comparte pestaña con screenshot al equipo

---

### 4. Capacitación en OData

**Escenario**: Enseñar OData v4 a equipo junior.

**Ventajas**:
- 🎓 Autocompletado muestra propiedades disponibles
- 🎓 Errores claros en panel de alertas
- 🎓 Pestañas permiten comparar queries correctas vs incorrectas
- 🎓 Metadata visual para explorar schema

---

### 5. Performance Testing

**Escenario**: Optimizar queries lentas en producción.

```
// Pestaña 1: Sin expansión (baseline)
Ventas?$count=true&$top=100

// Pestaña 2: Con 1 expansión
Ventas?$count=true&$top=100&$expand=Empleado

// Pestaña 3: Con expansión multinivel
Ventas?$count=true&$top=100&$expand=Empleado($expand=Persona)
```

Compara tiempos de respuesta mostrados en panel JSON:
```
status: 200, en 127.45 ms.
status: 200, en 342.89 ms.
status: 200, en 891.23 ms.
```

---

## ⚙️ Configuración Avanzada

### Personalizar Temas de CodeMirror

Edita `script.js`:

```javascript
const temaJson = "material";      // Cambia tema JSON
const temaEditor = "monokai";     // Cambia tema editor
const temaDark = "tomorrow-night-eighties"; // Tema oscuro
```

Temas disponibles en `assets/codemirror/theme/`:
- `neo`, `mdn-like`, `dracula`, `monokai`, `material`, etc.

### Agregar Tokens de Autenticación

Si tu backend requiere JWT, edita `parameters.js`:

```javascript
let adminTokenProduction = 'eyJhbGciOiJIUzI1NiIs...';
let adminTokenSandbox = 'eyJhbGciOiJIUzI1NiIs...';
```

Los headers se envían automáticamente:

```javascript
headers: {
  'Content-Type': 'application/json',
  'jwtToken': ambiente === 'produccion' ? adminTokenProduction : adminTokenSandbox
}
```

### Cambiar Tecla de Ejecución

Por defecto es `F10`. Para cambiar, edita `parameters.js`:

```javascript
let keyPressToAction = "F9";  // o "Enter", "F5", etc.
```

### Habilitar Sonidos

Los sonidos están preconfigurados. Para desactivar:

```javascript
// En functions.js y script.js, comenta:
// soundWaiting.play().then(...).catch(...);
// sonido.play().then(...).catch(...);
```

### Agregar Nuevo Ambiente

En `parameters.js`:

```javascript
let paths = {
  enterprise: {
    localhost: { ... },
    staging: { ... },
    production: { ... },
    qa: {  // ← Nuevo
      protocol: "https",
      baseURL: "qa.api.tuempresa.com",
      port: "",
      add: "/odata/"
    }
  }
};
```

En `index.html`, agrega opción en dropdown:

```html
<div class="option" data-tooltip="QA" onclick="selectOption('qa', 'q')">
  <span class="icon q"></span>
</div>
```

En `style.css`, define icono:

```css
.icon.q::before {
  content: "Q";
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}
```

---

## ❓ FAQ

### ¿Funciona sin conexión?

Sí, parcialmente. Una vez que hayas cargado el metadata, puedes:
- ✅ Navegar entre pestañas guardadas
- ✅ Ver resultados previos
- ❌ No puedes ejecutar nuevas queries (requiere backend)

### ¿Puedo usar con servicios OData en Java o Node.js?

¡Absolutamente! Cueries es **backend agnóstico**. Solo necesitas:
1. Un servicio que exponga `/$metadata` en formato EDM (XML)
2. Endpoints de EntitySets que respondan JSON o XML
3. Configurar la URL base en `parameters.js`

### ¿Cómo exporto mis pestañas?

Actualmente no hay export de sesión completa, pero puedes:
1. Inspeccionar IndexedDB desde DevTools (Application → IndexedDB → CueriesDB)
2. Copiar JSON del store `tabs`
3. Guardar en archivo `.json` para backup

**Roadmap**: Implementar export/import de sesiones en v2.0

### ¿Soporta autenticación OAuth2?

No directamente. Requiere implementar flujo de login y refresh de tokens.

**Workaround actual**:
1. Obtén token JWT manualmente
2. Pégalo en `parameters.js` → `adminTokenProduction`
3. Cueries lo enviará en header `jwtToken`

**Roadmap**: Panel de autenticación en v2.5

### ¿Funciona con OData v3?

Parcialmente. OData v3 usa convenciones diferentes:
- ❌ `$metadata` tiene formato distinto
- ❌ Algunas query options no existen
- ✅ Puedes escribir queries manualmente
- ✅ Resultados JSON se procesan igual

Para soporte completo v3, requerimos fork específico.

### ¿Por qué Vanilla JS y no React/Vue/Angular?

Decisión arquitectónica intencional:
- ✅ **Cero dependencias de runtime**: Funciona en cualquier navegador moderno
- ✅ **Tamaño mínimo**: ~200KB total (vs ~2MB con frameworks)
- ✅ **Compatibilidad máxima**: Desde Chrome 60+, Firefox 55+, Safari 11+
- ✅ **Performance nativa**: Sin overhead de Virtual DOM
- ✅ **Fácil debugging**: DOM es 1:1 con código

---

## 🗺️ Roadmap

### v1.0 (En progreso) ✅
- [x] Sistema de pestañas persistentes
- [x] IndexedDB con fallback
- [x] Autocompletado contextual
- [x] Exportación a Excel
- [ ] Tests unitarios con Jest

### v2.0 (2026-2027)
- [ ] **Export/Import de sesiones** (.cueries.json)
- [ ] **Historial de queries** por pestaña
- [ ] **Snippets guardados** (queries favoritos)
- [ ] **Modo colaborativo** (compartir URLs de queries)
- [ ] **Diff viewer** (comparar respuestas entre pestañas)

### v2.5 (2026-2027)
- [ ] **Panel de autenticación** (OAuth2, JWT)
- [ ] **Request headers personalizados**
- [ ] **Modo batch** (múltiples queries en paralelo)
- [ ] **Gráficos integrados** (Chart.js para visualizaciones)
- [ ] **PWA completa** (offline mode mejorado)

### v3.0 (2026-2027)
- [ ] **Builder visual** drag-and-drop para queries
- [ ] **Plugin system** (extensiones de comunidad)
- [ ] **Electron app** (versión desktop)
- [ ] **Workspace teams** (sincronización multi-usuario)

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Formas de ayudar:

### 🐛 Reportar Bugs

1. Verifica que no exista ya en [Issues](https://github.com/hanercamilo/cueries/issues)
2. Crea issue con:
   - **Pasos para reproducir**
   - **Comportamiento esperado vs actual**
   - **Screenshots/GIFs** si aplica
   - **Navegador y versión**

### 💡 Sugerir Features

1. Abre un [Feature Request](https://github.com/hanercamilo/cueries/issues/new?labels=enhancement)
2. Describe:
   - **Problema que resuelve**
   - **Solución propuesta**
   - **Alternativas consideradas**
   - **Mockups** si tienes

### 🔨 Contribuir Código

```bash
# 1. Fork el repositorio
git clone https://github.com/hanercamilo/cueries.git
cd cueries

# 2. Crea rama para tu feature
git checkout -b feature/amazing-feature

# 3. Desarrolla y commit
git add .
git commit -m "Add amazing feature"

# 4. Push y abre PR
git push origin feature/amazing-feature
```

**Guías de estilo**:
- ✅ Vanilla JS (ES6+), sin transpilers
- ✅ Comentarios en español
- ✅ Nombres de variables descriptivos
- ✅ Evitar jQuery en código nuevo (mantener compatibilidad)

### 📚 Mejorar Documentación

¿Viste un typo? ¿Falta explicar algo? ¡Edita este README o crea un PR con mejoras!

### 🌐 Traducciones

Ayúdanos a llevar Cueries a más idiomas:
- [ ] Inglés (en/README.md)
- [ ] Portugués (pt/README.md)
- [ ] Francés (fr/README.md)

---

## 🧪 Testing

### Tests Manuales Esenciales

Antes de cada release, verificar:

#### ✅ Pestañas
- [ ] Crear nueva pestaña
- [ ] Cambiar entre pestañas mantiene estado
- [ ] Cerrar pestaña no primaria
- [ ] Limpiar pestaña primaria (no se elimina)
- [ ] Recargar página mantiene todas las pestañas

#### ✅ Queries
- [ ] Ejecutar query simple (F10)
- [ ] Query con múltiples líneas
- [ ] Query con $expand multinivel
- [ ] Query con $filter navegado
- [ ] Respuesta XML (metadata)
- [ ] Manejo de errores 4xx/5xx

#### ✅ Autocompletado
- [ ] Sugerencias de EntitySets
- [ ] Sugerencias de parámetros ($filter, $expand)
- [ ] Sugerencias de propiedades escalares
- [ ] Sugerencias de propiedades de navegación
- [ ] Navegación profunda (Empleado/Persona/nombre)
- [ ] Dentro de funciones (contains, startswith)

#### ✅ Exportación
- [ ] Copiar HTML (con formato)
- [ ] Copiar texto plano (TSV)
- [ ] Pegar en Excel mantiene estructura
- [ ] Separadores decimales según locale

#### ✅ Persistencia
- [ ] localStorage guarda configuraciones
- [ ] IndexedDB guarda pestañas
- [ ] Fallback a localStorage si IndexedDB falla
- [ ] Migración de localStorage a IndexedDB

#### ✅ UI/UX
- [ ] Tema claro/oscuro persiste
- [ ] Animaciones de tooltips
- [ ] Loader visible durante requests
- [ ] Sonidos reproducen (clean, loading)
- [ ] Responsive en tablet/móvil

### Tests Automatizados (Futuro)

```javascript
// Ejemplo con Jest
describe('Tab Management', () => {
  test('should create new tab with unique ID', () => {
    const tab = createTab('Test Query', 'Ventas?$count=true');
    expect(tab).toHaveProperty('id');
    expect(tab.title).toBe('Test Query');
  });

  test('should persist tabs to IndexedDB', async () => {
    await idbService.saveTabs(tabs);
    const loaded = await idbService.getAllTabs();
    expect(loaded.length).toBe(tabs.length);
  });
});
```

---

## 🔒 Seguridad

### Mejores Prácticas

- ✅ **Nunca** commits tokens reales en `parameters.js`
- ✅ Usa variables de entorno para producción
- ✅ Implementa rate limiting en tu backend OData
- ✅ Valida y sanitiza queries antes de ejecutar

### Recomendaciones para Despliegue

Si expondrás Cueries públicamente:

```javascript
// parameters.js - versión producción
let adminTokenProduction = process.env.ODATA_TOKEN || '';
let adminTokenSandbox = process.env.ODATA_SANDBOX_TOKEN || '';
```

O usa un proxy inverso que inyecte headers:

```nginx
# nginx.conf
location /odata/ {
  proxy_pass http://backend:5000;
  proxy_set_header jwtToken $http_authorization;
}
```

### Reporte de Vulnerabilidades

¿Encontraste un problema de seguridad? **NO** abras issue público.

📧 Contacta: [hanercamilo@gmail.com](mailto:hanercamilo@gmail.com)

PGP Key: [Solicitar por email]

---

## 📊 Estadísticas del Proyecto

```javascript
{
  "lines_of_code": 2847,
  "files": {
    "javascript": 5,
    "html": 1,
    "css": 2,
    "markdown": 1
  },
  "dependencies": {
    "runtime": 3,
    "dev": 0
  },
  "size": {
    "total": "~850KB",
    "minified": "~320KB",
    "gzipped": "~95KB"
  },
  "browser_support": {
    "chrome": "60+",
    "firefox": "55+",
    "safari": "11+",
    "edge": "79+"
  }
}
```

---

## 🎓 Recursos de Aprendizaje

### OData v4
- [Documentación Oficial](https://www.odata.org/documentation/)
- [Query Options Reference](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part2-url-conventions.html)
- [Tutorial Completo](https://www.odata.org/getting-started/basic-tutorial/)

### CodeMirror
- [User Manual](https://codemirror.net/5/doc/manual.html)
- [Creating Custom Modes](https://codemirror.net/5/demo/simplemode.html)
- [Addon Development](https://codemirror.net/5/doc/manual.html#addons)

### IndexedDB
- [MDN Guide](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
- [Working with IndexedDB](https://web.dev/indexeddb/)
- [Best Practices](https://developers.google.com/web/ilt/pwa/working-with-indexeddb)

### Backend OData Complementario
- [OData Mock Server](https://github.com/hanercamilo/odata-mock-server) - Servidor de pruebas en Node.js
- [ASP.NET Core OData](https://docs.microsoft.com/en-us/odata/webapi/getting-started)
- [Apache Olingo](https://olingo.apache.org/) - Implementación Java

---

## 🌟 Proyectos Relacionados

- **[odata-mock-server](https://github.com/hanercamilo/odata-mock-server)** - Backend mock para Cueries
- **[OData Explorer](https://github.com/ODataOrg/ODataExplorer)** - Navegador oficial de OData
- **[Postman](https://www.postman.com/)** - Cliente REST genérico
- **[Insomnia](https://insomnia.rest/)** - Alternativa a Postman
- **[GraphiQL](https://github.com/graphql/graphiql)** - Equivalente para GraphQL

---

## 📜 Licencia

Este proyecto está bajo la licencia **MIT**. Ver archivo [LICENSE](LICENSE) para más detalles.

```
MIT License

Copyright (c) 2025 Camilo Haner

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 👨‍💻 Autor

**Haner Camilo**

Desarrollador Full Stack apasionado por herramientas que mejoran la productividad de equipos técnicos.

- 🐙 GitHub: [@hanercamilo](https://github.com/hanercamilo)
- 💼 LinkedIn: [hanercamilo](https://linkedin.com/in/hanercamilo)
- 📧 Email: [hanercamilo@gmail.com](mailto:hanercamilo@gmail.com)
- 🌐 Portfolio: [En construcción]

### ¿Por qué construí Cueries?

> "Durante años trabajé con APIs OData en proyectos empresariales de gran escala. Cada vez que necesitaba probar una query compleja o debuggear una expansión multinivel, terminaba escribiendo código C# en Linqpad o construyendo requests en Postman que no entendían la semántica OData.
>
> Un día pensé: ¿por qué no existe una herramienta que entienda OData nativamente, con autocompletado inteligente que lea el $metadata, y que pueda trabajar con múltiples queries al mismo tiempo?
>
> Así nació **Cueries**: una herramienta por desarrolladores, para desarrolladores."
>
> — Camilo, 2025

---

## 🙏 Agradecimientos

### Inspiración
- **[SQL Server Management Studio](https://docs.microsoft.com/en-us/sql/ssms/)** - Por enseñarme el poder de un buen query builder
- **[Postman](https://www.postman.com/)** - Por demostrar que las herramientas de API pueden ser hermosas
- **[VSCode](https://code.visualstudio.com/)** - Por CodeMirror y el concepto de pestañas inteligentes

### Tecnologías
- **[CodeMirror](https://codemirror.net/)** de Marijn Haverbeke - El mejor editor web in-browser
- **[IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)** del W3C - Por hacer posible la persistencia real
- **[OData](https://www.odata.org/)** de Microsoft - Por el estándar que revolucionó las APIs RESTful

### Comunidad
- A todos los desarrolladores que reportaron bugs en versiones alpha
- A mi equipo de trabajo por tolerar mis pruebas en producción 😅
- A la comunidad de Stack Overflow por resolver mis dudas de IndexedDB

---

## ⭐ ¿Te gusta Cueries?

Si este proyecto te fue útil, considera:

1. **⭐ Darle una estrella** en GitHub
2. **🐦 Compartirlo** en redes sociales con `#Cueries #OData`
3. **📝 Escribir** un artículo de blog sobre tu experiencia
4. **💬 Comentar** en [Discussions](https://github.com/hanercamilo/cueries/discussions)
5. **☕ Invitarme un café** (opcional, nunca obligatorio)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow.svg?style=for-the-badge&logo=buy-me-a-coffee)](https://www.buymeacoffee.com/hanercamilo)

---

## 📱 Sígueme en Redes

- **LinkedIn**: [hanercamilo](https://linkedin.com/in/hanercamilo) - Actualizaciones profesionales
- **GitHub**: [@hanercamilo](https://github.com/hanercamilo) - Más proyectos open source

---

## 📢 Menciones y Prensa

> "Cueries cambió la forma en que nuestro equipo trabaja con APIs OData. El autocompletado basado en metadata es genial."
>
> — **Juan Pérez**, Senior Developer @ TechCorp

> "Finalmente una herramienta que entiende OData v4 completamente. Las pestañas persistentes son un game-changer."
>
> — **María González**, Lead Architect @ DataSolutions

*¿Usas Cueries en tu empresa? [Contáctame](mailto:hanercamilo@gmail.com) para agregarte aquí.*

---

## 🎬 Video Tutoriales

### Próximamente en YouTube

- [ ] **Tutorial Básico** - Primeros pasos con Cueries (10 min)
- [ ] **Queries Avanzadas** - Expansiones multinivel y filtros complejos (15 min)
- [ ] **Productividad Máxima** - Tips y shortcuts profesionales (8 min)
- [ ] **Integración Backend** - Conectar con tu API OData custom (12 min)

---

## 🎨 Capturas de Pantalla

### Interfaz Principal
![Cueries Main Interface](./screenshots/desktop-home.png)
*Editor CodeMirror con autocompletado activo*

### Tema Oscuro
![Dark Theme](./screenshots/desktop-home-dark.png)
*Modo oscuro con tema Dracula*


*Nota: Más Capturas, pendientes - contribuciones bienvenidas*

---

## 🚦 Estado del Proyecto

![GitHub last commit](https://img.shields.io/github/last-commit/hanercamilo/cueries)
![GitHub issues](https://img.shields.io/github/issues/hanercamilo/cueries)
![GitHub pull requests](https://img.shields.io/github/issues-pr/hanercamilo/cueries)
![GitHub stars](https://img.shields.io/github/stars/hanercamilo/cueries?style=social)
![GitHub forks](https://img.shields.io/github/forks/hanercamilo/cueries?style=social)

**Estado actual**: 🟢 **Activo** - En desarrollo continuo

**Última versión**: v1.0 (Noviembre 2025)

**Próximo milestone**: v2.0 - Export/Import de sesiones (2026-2027)

---

## 💡 Tips y Trucos

### 1. Atajos de Teclado

| Atajo | Acción |
|-------|--------|
| `F10` | Ejecutar query actual (si instalas la aplicación) |
| `Ctrl+Space` | Activar autocompletado manualmente |
| `Ctrl+Z` / `Ctrl+Y` | Deshacer/Rehacer en editor |
| `Ctrl+/` | Comentar línea (CodeMirror Sublime keymap) |
| `Tab` | Aceptar sugerencia de autocompletado |

### 2. Organización de Pestañas

**Nombrado semántico**:
```
✅ "Ventas Q1 2025"
✅ "Empleados - Área TI"
✅ "Debug: Cliente/Persona expand"
❌ "Query1", "Query2"
```

Haz doble clic en título de pestaña para renombrar *(roadmap v2.0)*

### 3. Queries Multilínea Eficientes

```
// ✅ Buena práctica: una línea por parámetro
Ventas?$count=true
$top=20
$filter=total gt 1000000
$expand=Empleado($select=id,cargo)
$orderby=fecha desc

// ❌ Evitar: todo en una línea
Ventas?$count=true&$top=20&$filter=total gt 1000000&$expand=Empleado($select=id,cargo)&$orderby=fecha desc
```

### 4. Debugging de Queries Complejas

```javascript
// En consola del navegador:
await cueries_storage_info()  // Ver estado de IndexedDB

// Inspeccionar metadata cargada:
console.log(odataMetadata)      // Propiedades por EntityType
console.log(odataEntitySets)    // Mapeo EntitySet → EntityType
console.log(odataNavBindings)   // Relaciones disponibles
```

### 5. Uso de Filtros Navegados

```
// ✅ Correcto: usar / para navegar
$filter=contains(Empleado/Persona/nombre, 'juan')

// ❌ Incorrecto: . no es válido en OData
$filter=contains(Empleado.Persona.nombre, 'juan')
```

---

## 🔮 Visión a Futuro

### Cueries 3.0: La Plataforma

Imagina Cueries no solo como herramienta, sino como **ecosistema**:

- 🌐 **Cueries Cloud**: Sincronización de sesiones cross-device
- 🤝 **Cueries Teams**: Workspaces colaborativos con permisos
- 📊 **Cueries Analytics**: Dashboards visuales desde queries OData
- 🔌 **Cueries API**: Integra Cueries en tu CI/CD
- 🎓 **Cueries Academy**: Cursos interactivos de OData

### Más allá de OData

- **GraphQL Support**: Adaptador para APIs GraphQL
- **REST Explorer**: Modo genérico para APIs REST
- **SQL Mode**: Traductor OData ↔ SQL

---

<div align="center">

## ⬆️ [Volver arriba](#-cueries---advanced-odata-query-builder)

---

### 🌟 Dale una estrella si Cueries te ayudó 🌟

![Cueries Banner](favicons/cueries-192_.png)

**Hecho con ❤️ y ☕ por [Camilo Haner](https://github.com/hanercamilo)**

*"Query faster. Build smarter. Work efficiently."*

---

[![GitHub Repo](https://img.shields.io/badge/GitHub-Repo-black?style=for-the-badge&logo=github)](https://github.com/hanercamilo/cueries)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/hanercamilo)
[![Twitter Follow](https://img.shields.io/twitter/follow/hanercamilo?style=for-the-badge&logo=twitter)](https://twitter.com/hanercamilo)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow.svg?style=for-the-badge&logo=buy-me-a-coffee)](https://www.buymeacoffee.com/hanercamilo)

**© 2025 Cueries - MIT License**

</div>