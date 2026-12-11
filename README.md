# IABastct — Plataforma Inteligente de Abastecimiento B2B

Este proyecto constituye una demostración de las funcionalidades esenciales de conexión, cotización inteligente y evaluación objetiva entre compradores y proveedores de insumos.

---

## Descripción general

**IABastct** es una aplicación web diseñada para agilizar la búsqueda y comparación de proveedores. Permite a los compradores realizar cotizaciones mediante lenguaje natural asistido por inteligencia artificial o explorar el catálogo manualmente, mientras que los proveedores gestionan su inventario y precios en tiempo real.

---

## Arquitectura y tecnologías utilizadas

### 1. Base de datos (Supabase / PostgreSQL)
Toda la persistencia de datos se gestiona en **Supabase** mediante su API REST y un esquema relacional compuesto por cuatro tablas principales y una vista consolidada:
- `proveedores`: Directorio de empresas registradas, zona de cobertura y estatus de verificación.
- `productos`: Catálogo de insumos con nombre, unidad de medida y descripción opcional.
- `ofertas`: Condiciones comerciales activas (precio unitario, stock disponible, pedido mínimo y días de entrega).
- `resenas`: Evaluaciones basadas en métricas objetivas de cumplimiento (`a_tiempo`, `completo`, `precio_respetado` y comentarios).
- `ofertas_vista`: Vista SQL que cruza las ofertas vigentes con los datos del producto, el proveedor y su porcentaje promedio de cumplimiento calculado dinámicamente.

### 2. Motor de búsqueda inteligente (Workflow en n8n)
Para procesar solicitudes complejas en lenguaje natural, se implementó un flujo automatizado en **n8n** que actúa como backend sin servidor:
1. **Recepción de consulta (`Webhook`):** Recibe desde el frontend la petición del comprador.
2. **Interpretación con IA (`AI Agent`):** Un agente de lenguaje estructura la solicitud del usuario en un formato JSON estandarizado, extrayendo los productos solicitados, cantidades y filtros (presupuesto máximo, zonas de entrega, días límite o proveedores verificados).
3. **Consulta de catálogo (`Supabase - Get Many`):** Obtiene las ofertas disponibles desde `ofertas_vista`.
4. **Cálculo, filtrado y ranking:** Evalúa las combinaciones posibles según disponibilidad, precio y cumplimiento, devolviendo al frontend las mejores opciones ordenadas para el comprador.

### 3. Frontend (HTML, CSS y JavaScript puro)
El frontend fue construido **sin frameworks ni dependencias externas**, utilizando únicamente **HTML5, CSS3 y JavaScript Vanilla** conectado directamente a las APIs de Supabase y n8n mediante un archivo central de configuración (`config.js`).

La interfaz está organizada bajo una **arquitectura de portales aislados por rol**, donde cada vista corresponde a una función específica y la navegación está restringida exclusivamente a las herramientas del tipo de cuenta activo:

```text
/
├── index.html                  # Selector inicial de perfil (Comprador / Proveedor)
├── config.js                   # Credenciales de Supabase, Webhook de n8n y PIN
├── /usuarios                   # Portal exclusivo para Compradores
│   ├── index.html              # Buscador inteligente con IA
│   ├── explorar.html           # Exploración manual por proveedores y productos
│   └── calificar.html          # Evaluación objetiva de proveedores
└── /proveedores                # Portal exclusivo para Proveedores
    ├── registrar-proveedor.html # Alta de empresas mediante PIN de autorización
    └── agregar-producto.html    # Publicación de ofertas y alta de nuevos insumos
```

---

## Configuración obligatoria (`config.js`) y ejecución

### 1. Crear el archivo `config.js`
Por seguridad, las llaves de conexión no se incluyen directamente en el código HTML. Antes de ejecutar la aplicación, **es indispensable crear (o verificar) el archivo `config.js` en la carpeta raíz** del proyecto, ya que todas las vistas (`usuarios/` y `proveedores/`) lo importan mediante `../config.js` para comunicarse con Supabase y n8n.

Crea el archivo `config.js` en la raíz con la siguiente estructura y coloca tus credenciales reales:

```javascript
window.APP_CONFIG = {
  // URL del Webhook de producción de tu flujo en n8n (para el buscador con IA)
  N8N_WEBHOOK_URL: "https://instancia.app.n8n.cloud/webhook/id-webhook",

  // URL base de Supabase
  SUPABASE_URL: "https://proyecto.supabase.co",

  // Llave pública de Supabase (anon key). 
  SUPABASE_ANON_KEY: "sb_publishable_anon_key",

  // PIN de autorización para dar de alta nuevos proveedores
  PROVEEDOR_PIN: "1234"
};
```

### 2. Ejecución del proyecto en Visual Studio Code
Para levantar y visualizar la aplicación localmente desde **Visual Studio Code**:

1. **Abre la carpeta raíz del proyecto** en VS Code.
2. **Para abrir la sección de usuario (Comprador):**
   - Abre el archivo `usuarios/index.html`.
   - Haz **clic derecho sobre la pestaña del archivo `index.html`** en la barra superior del editor.
   - Selecciona la opción **Open in Integrated Browser**.
3. **Para abrir el entorno del proveedor:**
   - Abre el archivo `proveedores/registrar-proveedor.html`.
   - Aplica el mismo procedimiento: haz **clic derecho sobre la pestaña del archivo `registrar-proveedor.html`** y selecciona **Open in Integrated Browser**.
