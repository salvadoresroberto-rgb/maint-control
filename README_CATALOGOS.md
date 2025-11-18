# GUÍA RÁPIDA - CATÁLOGOS EDITABLES
## MaintControl Pro v2.0

---

## ACCESO AL SISTEMA

### Credenciales de Prueba:
- **Supervisor**: `supervisor` / `super123`
- **Mecánico**: `mecanico1` / `mec123`

**IMPORTANTE**: Solo el rol **SUPERVISOR** tiene acceso a la gestión de catálogos.

---

## GESTIÓN DE EQUIPOS

### Ver Equipos
1. Login como supervisor
2. Click en "Catálogos" en el menú lateral
3. Asegúrate de estar en la pestaña "Equipos"
4. Verás la tabla con todos los equipos registrados

### Crear Nuevo Equipo
1. Click en botón "Nuevo Equipo" (esquina superior derecha)
2. Completa el formulario:
   - **Código**: Identificador único (ej: BOM-450)
   - **Nombre**: Nombre descriptivo del equipo *obligatorio
   - **Área**: Departamento o zona *obligatorio
   - **Ubicación**: Ubicación física específica (opcional)
   - **Fabricante**: Marca del equipo (opcional)
   - **Modelo**: Número de modelo (opcional)
   - **Estado**: Selecciona el estado actual *obligatorio
3. Click en "Crear Equipo"

### Editar Equipo
1. Localiza el equipo en la tabla
2. Click en el icono de lápiz (azul)
3. Modifica los campos necesarios
4. Click en "Actualizar"

### Eliminar Equipo
1. Localiza el equipo en la tabla
2. Click en el icono de papelera (rojo)
3. Confirma la eliminación en el cuadro de diálogo
4. El equipo se eliminará permanentemente

---

## GESTIÓN DE REPUESTOS

### Ver Repuestos
1. Login como supervisor
2. Click en "Catálogos" en el menú lateral
3. Click en la pestaña "Repuestos"
4. Verás la tabla con todos los repuestos registrados

**ALERTA DE STOCK BAJO**: Los repuestos con stock igual o menor al stock mínimo se muestran con icono de advertencia en rojo.

### Crear Nuevo Repuesto
1. Click en botón "Nuevo Repuesto" (esquina superior derecha)
2. Completa el formulario:
   - **Código**: SKU o código interno (ej: ROD-6205)
   - **Nombre**: Descripción del repuesto *obligatorio
   - **Categoría**: Clasificación del material *obligatorio
   - **Stock Actual**: Cantidad disponible *obligatorio
   - **Stock Mínimo**: Nivel de reposición *obligatorio
   - **Unidad de Medida**: Selecciona la unidad *obligatorio
   - **Proveedor**: Nombre del proveedor (opcional)
   - **Precio Unitario**: Precio en € (opcional)
3. Click en "Crear Repuesto"

### Editar Repuesto
1. Localiza el repuesto en la tabla
2. Click en el icono de lápiz (azul)
3. Modifica los campos necesarios (ej: actualizar stock)
4. Click en "Actualizar"

### Eliminar Repuesto
1. Localiza el repuesto en la tabla
2. Click en el icono de papelera (rojo)
3. Confirma la eliminación
4. El repuesto se eliminará permanentemente

---

## INTEGRACIÓN CON OTROS MÓDULOS

### Impacto en Informes Diarios (Mecánicos)
Cuando un mecánico crea un nuevo informe diario:
- El selector de "Equipo" se actualiza automáticamente con los equipos del catálogo
- Solo se muestran equipos actualmente registrados

### Impacto en Solicitudes de Repuestos (Mecánicos)
Cuando un mecánico solicita repuestos:
- El selector muestra todos los repuestos del catálogo
- Se muestra el stock actual de cada repuesto
- Los mecánicos pueden ver qué materiales están disponibles

### Impacto en Reportes del Supervisor
Los informes y análisis del supervisor utilizan:
- Nombres actualizados de equipos
- Categorías correctas de repuestos
- Datos sincronizados en tiempo real

---

## CONSEJOS Y MEJORES PRÁCTICAS

### Códigos de Equipos
✅ Usar formato consistente: `[TIPO]-[NUMERO]`
- Ejemplo: BOM-301 (Bomba 301)
- Ejemplo: COM-405 (Compresor 405)
- Ejemplo: REA-201 (Reactor 201)

### Códigos de Repuestos
✅ Incluir información relevante en el código:
- Ejemplo: ROD-6205-2RS (Rodamiento tipo 6205 2RS)
- Ejemplo: FIL-HEPA-H14 (Filtro HEPA clase H14)
- Ejemplo: VAL-SOL-24V (Válvula solenoide 24VDC)

### Gestión de Stock
✅ Revisar periódicamente los repuestos con stock bajo
✅ Ajustar los niveles de stock mínimo según demanda real
✅ Actualizar precios unitarios para control de costes

### Mantenimiento del Catálogo
✅ Eliminar equipos dados de baja definitivamente
✅ Mantener información de fabricante/modelo actualizada
✅ Usar estados consistentes para los equipos

---

## ESTADOS DE EQUIPOS DISPONIBLES

- **Operativo**: Equipo funcionando normalmente
- **Mantenimiento**: Equipo en mantenimiento programado
- **Fuera de Servicio**: Equipo inoperativo
- **Reserva**: Equipo de respaldo no en uso

---

## UNIDADES DE MEDIDA DISPONIBLES

- **unidad**: Para piezas discretas (rodamientos, válvulas, sensores)
- **metro**: Para cables, tuberías, cintas
- **kg**: Para materiales a granel
- **litro**: Para líquidos
- **caja**: Para materiales empaquetados
- **rollo**: Para materiales en rollo

---

## PREGUNTAS FRECUENTES

### ¿Los cambios son permanentes?
Sí, todos los cambios se guardan inmediatamente en el navegador (localStorage). Los datos persisten entre sesiones.

### ¿Puedo deshacer una eliminación?
No, las eliminaciones son permanentes. Se recomienda precaución y verificar antes de confirmar.

### ¿Los mecánicos pueden ver los catálogos?
Los mecánicos ven los equipos y repuestos en los selectores cuando crean informes o solicitan materiales, pero no pueden acceder a la vista de gestión de catálogos.

### ¿Puedo importar datos desde Excel?
Actualmente no está implementado. Los datos deben ingresarse manualmente a través de los formularios.

### ¿Hay límite de equipos o repuestos?
No hay límite técnico, pero se recomienda mantener catálogos organizados para mejor rendimiento.

### ¿Se pueden añadir campos personalizados?
No en la versión actual. Los campos disponibles son los que aparecen en los formularios.

### ¿Cómo limpio todos los datos?
Desde la consola del navegador (F12):
```javascript
localStorage.clear()
```
Luego recarga la página para restablecer datos de prueba.

---

## ATAJOS DE TECLADO

- **Tab**: Navegar entre campos del formulario
- **Enter**: Submit del formulario (cuando está en foco)
- **Esc**: Cerrar modal (cuando está abierto)

---

## SOPORTE

Para problemas técnicos o consultas:
- Revisa la documentación completa: `DOCUMENTACION_CATALOGOS_EDITABLES.md`
- Verifica la consola del navegador (F12) para errores
- Prueba limpiar la caché: Ctrl+Shift+R (Windows) o Cmd+Shift+R (Mac)

---

**Versión del Sistema**: MaintControl Pro 2.0  
**Última Actualización**: Noviembre 2025  
**Estado**: Producción - Completamente Funcional
