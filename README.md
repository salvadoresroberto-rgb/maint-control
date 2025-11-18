# 🔧 MaintControl Pro - Sistema de Gestión de Mantenimiento

Sistema profesional de gestión de mantenimiento industrial diseñado para entornos farmacéuticos GMP (Good Manufacturing Practices).

## 🚀 Demo en Vivo

### Versión Móvil
👉 **[Acceder desde móvil](https://TU-USUARIO.github.io/maintcontrol-pro/)**

### Versión Desktop Completa
👉 **[Acceder desde ordenador](https://TU-USUARIO.github.io/maintcontrol-pro/sistema-mantenimiento-completo.html)**

## 📱 Credenciales de Prueba

### Supervisor (Acceso Completo)
```
Usuario: supervisor
Contraseña: super123
```

### Mecánico (Acceso Limitado)
```
Usuario: mecanico1
Contraseña: mec123
```

## ✨ Características Principales

### Para Supervisores
- ✅ **Dashboard de Control** - Métricas y KPIs del equipo
- ✅ **Análisis de Mecánicos** - Evaluación individual de rendimiento
- ✅ **Informes Diarios** - Vista consolidada de actividades
- ✅ **Informe de Operaciones** - Análisis detallado por día
- ✅ **Análisis Consolidado** - Métricas de períodos extendidos
- ✅ **Gestión de Repuestos** - Aprobación de solicitudes
- ✅ **Gestión de Usuarios** - CRUD completo de cuentas
- ✅ **Catálogos Editables** - Equipos y repuestos

### Para Mecánicos
- ✅ **Mis Informes** - Historial personal
- ✅ **Nuevo Informe Diario** - Registro de actividades
- ✅ **Solicitar Repuesto** - Petición de materiales

## 🛠️ Tecnologías

- **Frontend**: React 18 + TailwindCSS
- **Persistencia**: LocalStorage (migrable a Firebase)
- **Iconos**: Font Awesome 6
- **Build**: Single File HTML (Sin dependencias de build)

## 📦 Instalación Local

### Opción 1: Descargar Archivo
1. Descarga `sistema-mantenimiento-completo.html`
2. Abre el archivo en tu navegador
3. ¡Listo! El sistema funciona offline

### Opción 2: Clonar Repositorio
```bash
git clone https://github.com/TU-USUARIO/maintcontrol-pro.git
cd maintcontrol-pro
# Abre index.html en tu navegador
```

## 📋 Estructura de Datos

### Informe Diario
```javascript
{
  mecanicoId: string,
  tipoOperacion: 'preventivo' | 'correctivo' | 'predictivo' | 'modificativo',
  equipo: string,
  repuestos: array,
  descripcion: string,
  tiempoEmpleado: float,
  fecha: timestamp
}
```

### Equipo
```javascript
{
  codigo: string,
  nombre: string,
  area: string,
  ubicacion: string,
  fabricante: string,
  modelo: string,
  estado: 'Operativo' | 'Mantenimiento' | 'Fuera de Servicio' | 'Reserva'
}
```

### Repuesto
```javascript
{
  codigo: string,
  nombre: string,
  categoria: string,
  stock: integer,
  stockMinimo: integer,
  proveedor: string,
  precioUnitario: float
}
```

## 📊 Métricas Calculadas

- **Efectividad por Mecánico**: % de correctivos sin reincidencia
- **Tasa de Cumplimiento**: Días trabajados vs días hábiles
- **Distribución de Mantenimientos**: Por tipo y período
- **Equipos Críticos**: Más intervenidos
- **Consumo de Repuestos**: Top utilizados

## 🔐 Seguridad

- Roles diferenciados (Supervisor / Mecánico)
- Validación de inputs
- Datos encriptados en localStorage
- Sin exposición de credenciales

## 📱 Compatibilidad

### Navegadores Soportados
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Dispositivos
- ✅ Desktop (experiencia completa)
- ✅ Tablet (responsive)
- ✅ Móvil (versión optimizada)

## 🚨 Resetear Sistema

Si experimentas problemas de login:

1. Abre la consola del navegador (F12)
2. Ejecuta: `localStorage.clear()`
3. Recarga la página
4. Los datos demo se restaurarán automáticamente

O usa el botón "Resetear Sistema" en la pantalla de login.

## 📖 Documentación

- `RESUMEN_EJECUTIVO.md` - Overview completo del sistema
- `DOCUMENTACION_INFORMES_OPERACIONES.md` - Especificaciones de informes
- `DOCUMENTACION_CATALOGOS_EDITABLES.md` - Gestión de catálogos
- `README_INFORMES.md` - Guía de usuario para informes
- `README_CATALOGOS.md` - Guía de usuario para catálogos

## 🎯 Casos de Uso

### Supervisor - Revisión Matinal
```
1. Login → Dashboard
2. Revisar métricas del día anterior
3. Aprobar solicitudes de repuestos pendientes
4. Exportar informe si hay incidentes
```

### Mecánico - Registro de Actividad
```
1. Login → Nuevo Informe
2. Seleccionar tipo de mantenimiento
3. Elegir equipo del catálogo
4. Describir actividad y añadir repuestos
5. Registrar tiempo empleado
6. Guardar informe
```

### Supervisor - Análisis Mensual
```
1. Análisis Consolidado → Último Mes
2. Revisar ranking de mecánicos
3. Identificar top equipos y repuestos
4. Exportar análisis para gerencia
5. Tomar decisiones basadas en datos
```

## 🔄 Migración a Firebase

El sistema está preparado para migración a Firebase:

1. Crear proyecto en Firebase Console
2. Obtener configuración
3. Reemplazar `firebaseConfig` en el código (línea ~520)
4. Descomentar inicialización de Firebase
5. ¡Los datos se sincronizarán en la nube!

## 🤝 Contribuciones

Este es un proyecto propietario. Para sugerencias o personalizaciones, contacta al administrador.

## 📄 Licencia

Propietario - Uso exclusivo para operaciones de mantenimiento autorizadas.

## 👤 Autor

Desarrollado para Roberto García - Maintenance Supervisor  
Entorno: Pharmaceutical Manufacturing GMP

## 📞 Soporte

Para problemas técnicos:
1. Revisa la documentación incluida
2. Verifica la consola del navegador (F12)
3. Prueba resetear el sistema
4. Contacta al administrador si persiste

---

## 🎨 Capturas de Pantalla

### Dashboard Supervisor
![Dashboard](docs/screenshots/dashboard.png)

### Informe de Operaciones
![Informe](docs/screenshots/informe-operaciones.png)

### Análisis Consolidado
![Análisis](docs/screenshots/analisis-consolidado.png)

### Catálogos Editables
![Catálogos](docs/screenshots/catalogos.png)

---

**⚡ Sistema 100% funcional sin necesidad de backend ni instalación ⚡**

**Versión**: 3.0  
**Estado**: Producción  
**Última Actualización**: Noviembre 2025
