# La Pompa - Sitio Web del Supermercado

Este es el sitio web oficial de La Pompa Supermercado, listo para desplegar en Netlify.

## 🚀 Despliegue en Netlify

### Opción 1: Despliegue mediante la interfaz web de Netlify

1. Ve a [Netlify](https://www.netlify.com/) e inicia sesión (o crea una cuenta gratuita)
2. Haz clic en "Add new site" → "Deploy manually"
3. Arrastra y suelta esta carpeta completa (`la-pompa-deploy`) en la zona de despliegue
4. ¡Listo! Tu sitio estará en línea en segundos

### Opción 2: Despliegue mediante Git

1. Sube esta carpeta a un repositorio de GitHub
2. En Netlify, haz clic en "Add new site" → "Import an existing project"
3. Conecta tu repositorio de GitHub
4. Netlify detectará automáticamente la configuración del archivo `netlify.toml`
5. Haz clic en "Deploy site"

### Opción 3: Despliegue mediante Netlify CLI

```bash
# Instalar Netlify CLI (solo la primera vez)
npm install -g netlify-cli

# Iniciar sesión en Netlify
netlify login

# Desplegar el sitio
netlify deploy --prod
```

## 📁 Estructura del Proyecto

```
la-pompa-deploy/
├── index.html          # Página principal
├── styles.css          # Estilos del sitio
├── script.js           # Funcionalidad JavaScript
├── netlify.toml        # Configuración de Netlify
├── README.md           # Este archivo
└── images/             # Imágenes del sitio
    ├── logo.png
    ├── hero.png
    ├── productos-frescos.png
    ├── abarrotes.png
    └── lacteos.png
```

## ✨ Características del Sitio

- 🎨 Diseño moderno y responsivo
- 🌙 Modo oscuro/claro
- 🔍 Búsqueda de productos en tiempo real
- 💬 Botón flotante de WhatsApp
- ⭐ Sección de testimonios
- 📱 100% responsive para móviles y tablets
- ⚡ Optimizado para rendimiento

## 🔧 Configuración

El archivo `netlify.toml` incluye:
- Configuración de publicación
- Redirecciones para SPA
- Headers de seguridad
- Configuración de caché para imágenes, CSS y JS

## 📞 Personalización

Para personalizar el número de WhatsApp, edita la línea 408 en `index.html`:

```html
<a href="https://wa.me/TU_NUMERO?text=Hola,%20quiero%20hacer%20un%20pedido%20en%20La%20Pompa"
```

Reemplaza `TU_NUMERO` con tu número de WhatsApp (formato internacional, sin +).

## 🌐 Dominio Personalizado

Una vez desplegado en Netlify, puedes configurar un dominio personalizado:

1. Ve a "Site settings" → "Domain management"
2. Haz clic en "Add custom domain"
3. Sigue las instrucciones para configurar tu dominio

## 📊 Análisis y Monitoreo

Netlify proporciona análisis básicos de forma gratuita. Para análisis más detallados, puedes integrar:
- Google Analytics
- Hotjar
- Microsoft Clarity

## 🔒 Seguridad

El sitio incluye headers de seguridad configurados en `netlify.toml`:
- X-Frame-Options
- X-XSS-Protection
- X-Content-Type-Options
- Referrer-Policy

## 📝 Licencia

© 2025 La Pompa Supermercado. Todos los derechos reservados.
