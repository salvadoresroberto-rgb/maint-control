# 🚀 GUÍA DE CONFIGURACIÓN GITHUB PAGES

## Pasos para Publicar MaintControl Pro en GitHub Pages

### 1. Crear Repositorio en GitHub

1. Ve a https://github.com/new
2. Nombre del repositorio: `maintcontrol-pro` (o el que prefieras)
3. Descripción: "Sistema profesional de gestión de mantenimiento industrial"
4. **Público** o Privado (según preferencia)
5. NO inicializar con README (ya lo tenemos)
6. Click en "Create repository"

### 2. Subir Archivos al Repositorio

#### Opción A: Vía Web Interface (Más Fácil)

1. En tu repositorio nuevo, click en "uploading an existing file"
2. Arrastra estos archivos:
   - `index.html` (versión móvil - landing page)
   - `sistema-mantenimiento-completo.html` (versión desktop completa)
   - `README.md` (documentación principal)
   - `.gitignore`
   - Todos los archivos `.md` de documentación
3. Click en "Commit changes"

#### Opción B: Vía Git CLI

```bash
# En la carpeta donde están tus archivos
git init
git add .
git commit -m "Initial commit: MaintControl Pro v3.0"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/maintcontrol-pro.git
git push -u origin main
```

### 3. Activar GitHub Pages

1. En tu repositorio, ve a **Settings** (⚙️)
2. En el menú lateral, click en **Pages**
3. En "Source", selecciona:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click en **Save**
5. Espera 1-2 minutos

### 4. ¡Listo! Tu Sitio Está Publicado

Tu aplicación estará disponible en:
```
https://TU-USUARIO.github.io/maintcontrol-pro/
```

**URLs específicas:**
- Móvil/Landing: `https://TU-USUARIO.github.io/maintcontrol-pro/`
- Desktop completo: `https://TU-USUARIO.github.io/maintcontrol-pro/sistema-mantenimiento-completo.html`

### 5. Actualizar el README

Edita el `README.md` y reemplaza `TU-USUARIO` con tu nombre de usuario de GitHub en las URLs.

---

## 📱 Configuración Recomendada

### Para Mejor Experiencia Móvil

Añade estos archivos opcionales:

#### `manifest.json` (Para PWA)
```json
{
  "name": "MaintControl Pro",
  "short_name": "MaintControl",
  "description": "Sistema de Gestión de Mantenimiento",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0a0e1a",
  "theme_color": "#667eea",
  "icons": [
    {
      "src": "icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

#### Crear Iconos
Puedes crear iconos simples con:
- https://www.favicon-generator.org/
- Sube un logo o usa el icono de herramientas

---

## 🔄 Actualizar el Sitio

Cada vez que hagas cambios:

### Vía Web:
1. Ve a tu archivo en GitHub
2. Click en el icono del lápiz (editar)
3. Haz los cambios
4. Commit changes
5. Los cambios se reflejan en 1-2 minutos

### Vía Git:
```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

---

## ⚙️ Configuraciones Avanzadas

### Custom Domain (Opcional)

Si tienes un dominio propio:

1. En GitHub Pages settings, añade tu dominio en "Custom domain"
2. En tu proveedor de DNS, crea un registro CNAME:
   - Name: `www`
   - Value: `TU-USUARIO.github.io`
3. Espera propagación DNS (5-30 minutos)

### HTTPS (Automático)

GitHub Pages proporciona HTTPS automático. Solo:
1. En Pages settings, marca "Enforce HTTPS"
2. ¡Listo! Tu sitio es seguro

---

## 🐛 Solución de Problemas

### El sitio no carga
- Espera 2-3 minutos después de activar Pages
- Verifica que el archivo se llame exactamente `index.html`
- Revisa en Settings > Pages que esté "Active"

### Error 404
- Asegúrate de usar la URL correcta con tu usuario de GitHub
- Verifica que los archivos estén en la raíz del repositorio
- No uses mayúsculas en los nombres de archivo

### Los datos no se guardan
- Esto es normal, localStorage es local al navegador
- Cada dispositivo/navegador tiene sus propios datos
- Para compartir datos entre dispositivos, implementa Firebase

### Login no funciona
- Usa el botón "Resetear Sistema" en la pantalla de login
- Abre consola (F12) y ejecuta: `localStorage.clear()`
- Recarga la página

---

## 📊 Monitorear Visitas

### GitHub Insights (Gratis)
En tu repositorio: Insights > Traffic
- Vistas únicas
- Clones del repo
- Referencias

### Google Analytics (Opcional)
Añade esto antes de `</head>` en tus archivos HTML:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=TU-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'TU-ID');
</script>
```

---

## 🎉 ¡Felicidades!

Tu sistema MaintControl Pro está ahora:
- ✅ Publicado en internet
- ✅ Accesible desde cualquier dispositivo
- ✅ Con URL profesional
- ✅ Con HTTPS seguro
- ✅ Sin costos de hosting

**Comparte tu URL con tu equipo y empieza a gestionar el mantenimiento profesionalmente.**

---

## 📞 Soporte

Si tienes problemas con GitHub Pages:
- Documentación oficial: https://docs.github.com/pages
- Foro de GitHub: https://github.community/

Para problemas con la aplicación:
- Revisa la documentación técnica incluida
- Usa el botón "Resetear Sistema"
- Verifica la consola del navegador (F12)

---

**¡Tu sistema está listo para producción!** 🚀
