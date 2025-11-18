# GUÍA RÁPIDA - INFORMES DE OPERACIONES
## MaintControl Pro v3.0

---

## ACCESO A LOS INFORMES

### Credenciales
- **Supervisor**: `supervisor` / `super123`

**IMPORTANTE**: Solo el rol **SUPERVISOR** tiene acceso a estos informes.

---

## INFORME DE OPERACIONES DIARIAS

### ¿Qué es?
Reporte completo de todas las actividades de mantenimiento realizadas en un día específico. Ideal para:
- Revisión diaria de operaciones
- Análisis de incidentes específicos
- Documentación de auditorías
- Seguimiento de actividad por turno

### Cómo Acceder
1. Login como supervisor
2. Click en "Informe Operaciones" en el menú lateral
3. Selecciona la fecha que deseas analizar
4. El sistema carga automáticamente todos los datos del día

### Información Disponible

#### Resumen Ejecutivo
- **Operaciones Totales**: Cantidad de informes registrados
- **Mecánicos Activos**: Cuántos mecánicos trabajaron ese día
- **Tiempo Total Empleado**: Suma de horas de todas las operaciones
- **Tiempo Promedio**: Media de duración por operación

#### Distribución por Tipo
Visualización de:
- Mantenimiento Preventivo
- Mantenimiento Correctivo
- Mantenimiento Predictivo
- Mantenimiento Modificativo

Con:
- Cantidad absoluta
- Porcentaje del total
- Barra de progreso visual

#### Equipos Más Intervenidos
Top 5 de equipos con más actividad del día:
- Ranking numerado
- Nombre del equipo
- Cantidad de intervenciones

#### Rendimiento por Mecánico
Para cada mecánico que trabajó ese día:
- Total de operaciones realizadas
- Tiempo total empleado
- Desglose por tipo de mantenimiento

#### Repuestos Utilizados
Top 5 de repuestos más consumidos en el día

#### Detalle Completo
Tabla con todas las operaciones:
- Hora exacta
- Mecánico responsable
- Tipo de mantenimiento
- Equipo intervenido
- Descripción de la actividad
- Repuestos utilizados
- Tiempo empleado

### Exportar Informe
1. Click en botón "Exportar"
2. Se descarga archivo TXT con toda la información
3. Nombre: `informe_operaciones_YYYY-MM-DD.txt`
4. Formato: Texto plano, fácil de leer y archivar

---

## ANÁLISIS CONSOLIDADO

### ¿Qué es?
Análisis de tendencias y métricas agregadas de períodos extendidos. Ideal para:
- Reuniones gerenciales
- Evaluación de rendimiento mensual
- Planificación de recursos
- Identificación de tendencias
- Análisis de productividad

### Cómo Acceder
1. Login como supervisor
2. Click en "Análisis Consolidado" en el menú lateral
3. Selecciona el período:
   - **Última Semana**: Últimos 7 días
   - **Último Mes**: Últimos 30 días
   - **Último Trimestre**: Últimos 90 días

### Información Disponible

#### Métricas Principales
5 KPIs clave:
1. **Operaciones**: Total de informes en el período
2. **Días Activos**: Días con al menos una operación
3. **Tasa de Actividad**: Porcentaje de días con actividad
4. **Tiempo Total**: Suma de horas del período
5. **Promedio/Día**: Media de operaciones por día activo

#### Distribución de Mantenimientos
Visualización circular grande mostrando:
- Cantidad de cada tipo
- Porcentaje del total
- Comparación visual

#### Ranking de Mecánicos
Lista ordenada de más a menos productivo:
- **1º lugar**: Medallón dorado
- **2º lugar**: Medallón plateado
- **3º lugar**: Medallón bronce
- **Resto**: Verde

Para cada mecánico:
- Total de operaciones
- Tiempo empleado
- Desglose por tipo
- Barra de progreso relativa

#### Actividad por Día de la Semana
Grid mostrando para cada día (Lun-Dom):
- Cantidad de operaciones
- Tiempo empleado
- Identifica patrones semanales

#### Top 10 Equipos Intervenidos
Lista completa de equipos con más actividad en el período

#### Top 10 Repuestos Consumidos
Lista completa de repuestos más utilizados en el período

### Exportar Análisis
1. Click en botón "Exportar"
2. Se descarga archivo TXT con toda la información
3. Nombre: `analisis_consolidado_[periodo]_YYYY-MM-DD.txt`
4. Formato: Texto plano con resumen ejecutivo

---

## CASOS DE USO PRÁCTICOS

### Escenario 1: Revisión Matinal
**Objetivo**: Revisar actividad del día anterior

1. Abrir "Informe Operaciones"
2. Fecha = Ayer
3. Revisar:
   - ¿Todos los mecánicos activos?
   - ¿Algún equipo con problemas recurrentes?
   - ¿Tiempos de operación normales?
4. Exportar si hay algo destacable
5. Archivar para histórico

### Escenario 2: Reunión Semanal
**Objetivo**: Presentar métricas del equipo

1. Abrir "Análisis Consolidado"
2. Seleccionar "Última Semana"
3. Revisar ranking de mecánicos
4. Identificar top 3 equipos con más actividad
5. Analizar distribución de mantenimientos
6. Exportar para presentación

### Escenario 3: Cierre de Mes
**Objetivo**: Evaluar rendimiento mensual

1. Abrir "Análisis Consolidado"
2. Seleccionar "Último Mes"
3. Revisar todas las métricas principales
4. Comparar con objetivos del mes
5. Identificar áreas de mejora
6. Exportar análisis completo
7. Compartir con gerencia

### Escenario 4: Investigación de Incidente
**Objetivo**: Analizar un problema específico

1. Abrir "Informe Operaciones"
2. Seleccionar fecha del incidente
3. Revisar detalle completo de operaciones
4. Identificar:
   - ¿Qué mecánico intervino?
   - ¿Qué repuestos se usaron?
   - ¿Cuánto tiempo tomó?
   - ¿Hubo múltiples intervenciones?
5. Documentar findings
6. Exportar para análisis raíz causa

### Escenario 5: Planificación de Recursos
**Objetivo**: Decidir necesidades de stock

1. Abrir "Análisis Consolidado"
2. Seleccionar "Último Trimestre"
3. Revisar "Top 10 Repuestos Consumidos"
4. Identificar repuestos de alta rotación
5. Cruzar con stock actual en Catálogos
6. Planificar compras basado en datos reales

---

## INTERPRETACIÓN DE MÉTRICAS

### Tasa de Actividad
- **100%**: Actividad todos los días (excelente)
- **70-90%**: Actividad normal con algunos días sin registros
- **<70%**: Posible problema con registro o baja actividad

### Tiempo Promedio por Operación
- **<1h**: Operaciones rápidas, posiblemente preventivas simples
- **1-3h**: Rango normal para mantenimientos mixtos
- **>3h**: Operaciones complejas o correctivas mayores

### Distribución de Mantenimientos (Ideal)
- **Preventivo**: 60-70% (indica mantenimiento proactivo)
- **Correctivo**: 20-30% (fallos inevitables)
- **Predictivo**: 5-10% (tecnología avanzada)
- **Modificativo**: 5-10% (mejoras continuas)

### Productividad por Mecánico
- **>15 operaciones/semana**: Alta productividad
- **10-15 operaciones/semana**: Productividad normal
- **<10 operaciones/semana**: Revisar cargas de trabajo

---

## TIPS Y MEJORES PRÁCTICAS

### Para Informes Diarios
✅ Revisar todos los días laborables
✅ Prestar atención a equipos con múltiples intervenciones
✅ Verificar tiempos inusualmente altos
✅ Exportar días con incidentes importantes
✅ Archivar exports para auditorías

### Para Análisis Consolidado
✅ Revisar mensualmente como mínimo
✅ Comparar mes a mes para identificar tendencias
✅ Usar para reuniones de rendimiento
✅ Basar decisiones de compra en Top 10 Repuestos
✅ Reconocer mecánicos top performers

### Exportación
✅ Nombrar archivos de forma consistente
✅ Mantener carpeta organizada por período
✅ Incluir exports en documentación de auditorías
✅ Compartir con gerencia para transparencia
✅ Usar como evidencia de cumplimiento GMP

---

## PREGUNTAS FRECUENTES

### ¿Los datos se actualizan en tiempo real?
Sí, cada vez que cambias la fecha o período, el sistema recalcula todas las métricas con los datos más recientes.

### ¿Puedo ver informes de hace varios meses?
Sí, el selector de fecha permite seleccionar cualquier fecha pasada. El análisis consolidado muestra datos históricos según el período seleccionado.

### ¿Qué formato tienen los archivos exportados?
Los archivos se exportan en formato TXT (texto plano), fácil de leer, imprimir y archivar. Son compatibles con cualquier visor de texto.

### ¿Por qué aparece "No hay datos"?
Esto significa que no hay informes registrados para esa fecha o período. Verifica que los mecánicos hayan completado sus informes diarios.

### ¿Puedo comparar dos períodos?
Actualmente no de forma directa. La recomendación es exportar ambos períodos y compararlos externamente.

### ¿Los informes cuentan operaciones de mecánicos inactivos?
No, solo se incluyen datos de mecánicos que tengan cuenta activa en el sistema.

### ¿Se pueden filtrar por tipo de mantenimiento?
En el Análisis Consolidado no hay filtros adicionales. Para análisis específicos por tipo, usa "Informes Diarios" del menú principal.

---

## ATAJOS Y PRODUCTIVIDAD

### Flujo Rápido de Revisión Matinal
1. `Informe Operaciones` → Ayer
2. Revisar resumen ejecutivo (10 seg)
3. Check equipos críticos (10 seg)
4. Check rendimiento mecánicos (10 seg)
5. Total: 30 segundos

### Flujo Rápido de Reunión Semanal
1. `Análisis Consolidado` → Última Semana
2. Screenshot de métricas principales
3. Screenshot de ranking mecánicos
4. Exportar archivo completo
5. Total: 1 minuto

### Flujo Rápido de Cierre Mensual
1. `Análisis Consolidado` → Último Mes
2. Revisar las 5 métricas principales
3. Exportar análisis
4. Comparar con mes anterior (archivo previo)
5. Documentar hallazgos
6. Total: 3 minutos

---

## SOPORTE

Para problemas técnicos:
- Revisa la documentación completa: `DOCUMENTACION_INFORMES_OPERACIONES.md`
- Verifica la consola del navegador (F12) para errores
- Asegúrate que hay datos registrados en el período
- Prueba con diferentes fechas/períodos

Para consultas de métricas:
- Revisa la sección "Interpretación de Métricas"
- Compara con períodos anteriores para contexto
- Consulta con gerencia sobre objetivos esperados

---

**Versión del Sistema**: MaintControl Pro 3.0  
**Módulos Nuevos**: Informe Operaciones + Análisis Consolidado  
**Última Actualización**: Noviembre 2025  
**Estado**: Producción - Completamente Funcional  
**Requisitos**: Rol Supervisor
