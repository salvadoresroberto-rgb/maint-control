# DOCUMENTACIÓN TÉCNICA - CATÁLOGOS EDITABLES
## Sistema MaintControl Pro - Gestión de Mantenimiento

---

## NUEVAS FUNCIONALIDADES IMPLEMENTADAS

### 1. CATÁLOGO DE EQUIPOS - CRUD COMPLETO

#### Campos del Modelo de Datos:
```javascript
{
  id: string (auto-generado),
  codigo: string (código identificador del equipo),
  nombre: string (nombre descriptivo) *obligatorio,
  area: string (área/departamento) *obligatorio,
  ubicacion: string (ubicación física específica),
  fabricante: string (marca/fabricante),
  modelo: string (número de modelo),
  estado: enum ['Operativo', 'Mantenimiento', 'Fuera de Servicio', 'Reserva'],
  fechaCreacion: ISO8601 timestamp
}
```

#### Operaciones CRUD Implementadas:

**CREATE - Nuevo Equipo:**
- Método: `dataManager.addEquipo(equipo)`
- Validaciones: nombre y área obligatorios
- Generación automática de ID único
- Timestamp de creación

**READ - Listado de Equipos:**
- Método: `dataManager.getEquipos()`
- Vista en tabla con todos los campos
- Indicadores visuales por estado
- Códigos en formato monoespaciado

**UPDATE - Editar Equipo:**
- Método: `dataManager.updateEquipo(id, datos)`
- Modal pre-poblado con datos existentes
- Actualización parcial permitida

**DELETE - Eliminar Equipo:**
- Método: `dataManager.deleteEquipo(id)`
- Confirmación obligatoria
- Eliminación permanente de localStorage

---

### 2. CATÁLOGO DE REPUESTOS - CRUD COMPLETO

#### Campos del Modelo de Datos:
```javascript
{
  id: string (auto-generado),
  codigo: string (SKU o código interno),
  nombre: string (nombre del repuesto) *obligatorio,
  categoria: string (clasificación) *obligatorio,
  stock: integer (cantidad disponible) *obligatorio,
  stockMinimo: integer (nivel de reposición) *obligatorio,
  unidadMedida: enum ['unidad', 'metro', 'kg', 'litro', 'caja', 'rollo'],
  proveedor: string (nombre del proveedor),
  precioUnitario: float (precio en €),
  fechaCreacion: ISO8601 timestamp
}
```

#### Operaciones CRUD Implementadas:

**CREATE - Nuevo Repuesto:**
- Método: `dataManager.addRepuesto(repuesto)`
- Validaciones: nombre, categoría, stock obligatorios
- Conversión automática de tipos numéricos
- ID único generado

**READ - Listado de Repuestos:**
- Método: `dataManager.getRepuestos()`
- Vista en tabla expandida
- Alertas visuales cuando stock ≤ stockMinimo
- Formato de precio con 2 decimales

**UPDATE - Editar Repuesto:**
- Método: `dataManager.updateRepuesto(id, datos)`
- Modal con formulario completo
- Preservación de campos no modificados

**DELETE - Eliminar Repuesto:**
- Método: `dataManager.deleteRepuesto(id)`
- Confirmación de usuario requerida
- Eliminación cascada

---

### 3. INTERFAZ DE USUARIO

#### Sistema de Pestañas (Tabs):
- Tab "Equipos": Vista y gestión de equipos industriales
- Tab "Repuestos": Vista y gestión de materiales/repuestos
- Navegación fluida con estado persistente
- Diseño responsive

#### Características Visuales:

**Tabla de Equipos:**
- Columnas: Código | Nombre | Área | Ubicación | Fabricante/Modelo | Estado | Acciones
- Badge de estado con código de colores:
  - Verde: Operativo
  - Azul: En Mantenimiento
  - Rojo: Fuera de Servicio
  - Gris: En Reserva
- Acciones inline: Editar (icono lápiz) | Eliminar (icono papelera)

**Tabla de Repuestos:**
- Columnas: Código | Nombre | Categoría | Stock Actual | Stock Mínimo | Unidad | Proveedor | Precio | Acciones
- Indicador visual de stock bajo (icono exclamación + texto rojo)
- Formato monetario europeo (€)
- Acciones inline: Editar | Eliminar

#### Modals de Formulario:

**Modal Equipos:**
- Layout de 2 columnas responsive
- Campos agrupados lógicamente
- Selector de estado dropdown
- Botones: Cancelar (gris) | Guardar (gradiente morado)

**Modal Repuestos:**
- Layout de 2 columnas responsive
- Campos numéricos con validación min/max
- Selector de unidad de medida
- Entrada de precio con step 0.01

---

### 4. ARQUITECTURA TÉCNICA

#### Gestión de Estado:
```javascript
// Estados React implementados:
const [equipos, setEquipos] = useState([])
const [repuestos, setRepuestos] = useState([])
const [showModalEquipo, setShowModalEquipo] = useState(false)
const [showModalRepuesto, setShowModalRepuesto] = useState(false)
const [editingEquipo, setEditingEquipo] = useState(null)
const [editingRepuesto, setEditingRepuesto] = useState(null)
const [activeTab, setActiveTab] = useState('equipos')
const [formEquipo, setFormEquipo] = useState({...})
const [formRepuesto, setFormRepuesto] = useState({...})
```

#### Flujo de Datos:

**Carga Inicial:**
```
useEffect() → loadData() → dataManager.get*() → setState()
```

**Creación:**
```
handleSubmit() → dataManager.add*() → localStorage.setItem() → loadData() → resetForm()
```

**Edición:**
```
handleEdit() → setState(formData) → showModal → handleSubmit() → dataManager.update*()
```

**Eliminación:**
```
handleDelete() → confirm() → dataManager.delete*() → localStorage.removeItem() → loadData()
```

#### Persistencia:
- Sistema de almacenamiento: localStorage
- Estructura de datos: JSON serializado
- Claves de storage:
  - `equipos`: array de objetos de equipos
  - `repuestos`: array de objetos de repuestos
- Sincronización inmediata tras cada operación

---

### 5. DATOS DE PRUEBA PRECONFIGURADOS

#### Equipos Demo (5 registros):
1. Bomba Centrífuga 301 - Grundfos CR-150
2. Compresor de Aire 405 - Atlas Copco GA-75
3. Reactor Batch 201 - De Dietrich QVF-5000L
4. Intercambiador Calor 302 - Alfa Laval M15-MFG
5. Sistema HVAC Sala Blanca 1 - Carrier 39M-180

#### Repuestos Demo (5 registros):
1. Rodamiento 6205 2RS - Stock: 25, Min: 10
2. Sello Mecánico 38mm - Stock: 12, Min: 5
3. Filtro HEPA H14 - Stock: 8, Min: 3
4. Válvula Solenoide 24VDC - Stock: 15, Min: 8
5. Sensor Temperatura PT100 - Stock: 20, Min: 6

---

### 6. SEGURIDAD Y VALIDACIONES

#### Restricciones de Acceso:
- Vista de catálogos: solo rol `supervisor`
- Operaciones CRUD: solo rol `supervisor`
- Mecánicos: no tienen acceso a esta sección

#### Validaciones del Lado del Cliente:
- Campos obligatorios: validación HTML5 `required`
- Tipos numéricos: `type="number"` con `min` y `step`
- Confirmación de eliminación: `confirm()` nativo del navegador
- Prevención de submit vacío

#### Validaciones del Lado de Datos:
- Conversión explícita de tipos: `parseInt()`, `parseFloat()`
- Generación de IDs únicos basados en timestamp
- Timestamps ISO8601 para trazabilidad

---

### 7. INTEGRACIÓN CON MÓDULOS EXISTENTES

#### Dependencias Directas:
- **Informes Diarios**: Selector de equipos usa `dataManager.getEquipos()`
- **Solicitudes de Repuestos**: Selector de repuestos usa `dataManager.getRepuestos()`
- **Nuevo Informe (Mecánicos)**: Dropdown de equipos actualizado automáticamente

#### Flujo de Sincronización:
```
CatalogosView.loadData() 
  → actualiza equipos/repuestos
  → storage.set()
  → otros componentes leen con storage.get()
  → selects se repueblan automáticamente
```

---

### 8. CARACTERÍSTICAS TÉCNICAS ADICIONALES

#### Responsividad:
- Breakpoint MD (768px): layout 2 columnas en formularios
- Breakpoint LG: tabla con scroll horizontal en móviles
- Modals adaptables con max-width

#### Accesibilidad:
- Labels asociados a inputs
- Placeholders descriptivos
- Estructura semántica de tablas
- Contraste de colores WCAG AA

#### Performance:
- Re-renders controlados con setState
- Sin useCallback/useMemo necesario (lista < 100 items)
- localStorage: operaciones síncronas < 1ms

#### Animaciones:
- Transiciones CSS en hover: 0.3s ease
- Fade-in de vista: 0.5s
- Modal slide-up: 0.3s cubic-bezier

---

## CASOS DE USO

### Caso 1: Supervisor Añade Nuevo Equipo
1. Accede a "Catálogos del Sistema"
2. Selecciona tab "Equipos"
3. Click en "Nuevo Equipo"
4. Completa formulario:
   - Código: BOM-450
   - Nombre: Bomba de Vacío Industrial
   - Área: Utilities
   - Fabricante: Busch
   - Estado: Operativo
5. Click en "Crear Equipo"
6. Sistema guarda y actualiza tabla
7. Equipo disponible inmediatamente en selector de mecánicos

### Caso 2: Supervisor Edita Stock de Repuesto
1. Accede a "Catálogos del Sistema"
2. Selecciona tab "Repuestos"
3. Localiza "Rodamiento 6205 2RS"
4. Click en icono de edición
5. Modifica:
   - Stock Actual: 15 (era 25)
6. Click en "Actualizar"
7. Sistema recalcula y muestra alerta si stock < mínimo

### Caso 3: Supervisor Elimina Equipo Obsoleto
1. Accede a "Catálogos del Sistema"
2. Tab "Equipos"
3. Localiza equipo a dar de baja
4. Click en icono papelera
5. Confirma eliminación en dialog
6. Equipo eliminado de tabla y localStorage
7. Ya no aparece en selectores de otras vistas

---

## MEJORAS FUTURAS SUGERIDAS

### Funcionalidades Adicionales:
1. **Exportación de datos**: CSV/Excel de catálogos
2. **Importación masiva**: Subida de archivo para carga bulk
3. **Historial de cambios**: Auditoría de modificaciones
4. **Búsqueda y filtros**: Por categoría, fabricante, estado
5. **Paginación**: Para catálogos > 50 items
6. **Códigos de barras**: Generación/lectura QR/EAN
7. **Imágenes**: Upload de fotos de equipos/repuestos
8. **Documentación adjunta**: PDFs de manuales/fichas técnicas
9. **Alertas automáticas**: Email cuando stock < mínimo
10. **Gestión de ubicaciones**: Mapa interactivo de planta

### Optimizaciones Técnicas:
1. Migración a Firebase Realtime Database
2. Índices de búsqueda para consultas rápidas
3. Virtualización de tablas largas (react-window)
4. Caché inteligente con service workers
5. Sincronización offline-first con IndexedDB

---

## SOPORTE Y MANTENIMIENTO

### Estructura del Código:
- **Línea ~560-690**: DataManager - CRUD methods
- **Línea ~2741-3420**: CatalogosView - Component completo
- **Línea ~600-670**: Inicialización de datos demo

### Debugging:
- Consola del navegador: `localStorage.getItem('equipos')`
- Consola del navegador: `localStorage.getItem('repuestos')`
- React DevTools: inspección de estado en tiempo real

### Resolución de Problemas:
- **Los cambios no persisten**: Verificar localStorage no deshabilitado
- **Datos corruptos**: `localStorage.clear()` + reload página
- **Modal no cierra**: Verificar handlers onClick correctos
- **Validación no funciona**: Revisar atributos `required` en inputs

---

## CONCLUSIÓN

El sistema de catálogos editables proporciona al supervisor control total sobre la configuración de equipos y repuestos del sistema MaintControl Pro. La arquitectura implementada es escalable, mantenible y sigue las mejores prácticas de desarrollo React.

**Versión**: 2.0
**Fecha**: Noviembre 2025
**Autor**: Sistema MaintControl Pro
**Estado**: Producción
