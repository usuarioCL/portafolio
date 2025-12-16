# 🚀 Instrucciones de Configuración - Portafolio

## ✅ Mejoras Implementadas

### 1. **Modo Oscuro/Claro** ✨
- Toggle en el header para cambiar entre temas
- Persistencia en localStorage
- Animaciones suaves de transición
- Soporte completo en todas las secciones

### 2. **Animaciones al Scroll** 🎬
- Efectos de aparición cuando las secciones entran en vista
- Intersection Observer para detectar visibilidad
- Animaciones suaves y profesionales

### 3. **Formulario de Contacto** 📧
- Formulario funcional con validación
- Estados de carga y mensajes de éxito/error
- Diseño responsive y accesible

### 4. **Botón Descargar CV** 📄
- Botón destacado en la sección Hero
- Icono descriptivo y hover effects

### 5. **Barras de Progreso en Habilidades** 📊
- Animación de progreso al hacer scroll
- Niveles personalizables para cada habilidad
- Iconos de tecnologías con Devicons

### 6. **Iconos de Tecnologías** 🎨
- Integración de Devicons CDN
- Logos reales para todas las tecnologías
- Colores y estilos profesionales

### 7. **SEO Mejorado** 🔍
- Meta tags completos
- Open Graph para redes sociales
- Twitter Cards
- Keywords y descripción optimizada

### 8. **Accesibilidad** ♿
- ARIA labels en todos los elementos interactivos
- Contraste de colores mejorado
- Navegación por teclado optimizada

## 🔧 Configuración Pendiente

### 1. Configurar EmailJS (Formulario de Contacto)

1. Crea una cuenta gratuita en [EmailJS](https://www.emailjs.com/)
2. Crea un nuevo servicio de email (Gmail, Outlook, etc.)
3. Crea una plantilla de email
4. Obtén tus credenciales:
   - Service ID
   - Template ID
   - Public Key

5. Actualiza `src/components/Contact.astro`:
```javascript
const EMAILJS_SERVICE_ID = 'tu_service_id';
const EMAILJS_TEMPLATE_ID = 'tu_template_id';
const EMAILJS_PUBLIC_KEY = 'tu_public_key';
```

6. Descomenta la línea de EmailJS en el formulario:
```javascript
await emailjs.send(EMAILJS_SERVICE_ID, EMAILJS_TEMPLATE_ID, data, EMAILJS_PUBLIC_KEY);
```

7. Agrega el script de EmailJS en `src/layouts/Layout.astro`:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
<script>
  emailjs.init('TU_PUBLIC_KEY');
</script>
```

### 2. Agregar tu CV en PDF

1. Coloca tu CV en formato PDF en la carpeta `public/`
2. Renómbralo a `cv-eduardo-carrion.pdf`
3. El botón de descarga ya está configurado en la sección Hero

### 3. Agregar Imágenes de Proyectos

1. Coloca imágenes de tus proyectos en `public/img/`
2. Nombra las imágenes como: `project1.jpg`, `project2.jpg`, etc.
3. Las imágenes ya están referenciadas en `src/components/Projects.astro`

Dimensiones recomendadas: 800x600px

### 4. Agregar Open Graph Image

1. Crea una imagen para compartir en redes sociales (1200x630px)
2. Guárdala como `public/og-image.jpg`
3. La imagen ya está referenciada en los meta tags

### 5. Actualizar URLs en Meta Tags

Edita `src/layouts/Layout.astro` y reemplaza:
```html
<meta property="og:url" content="https://tudominio.com" />
<meta property="og:image" content="https://tudominio.com/og-image.jpg" />
<meta name="twitter:image" content="https://tudominio.com/og-image.jpg" />
```

## 🎨 Personalización

### Colores
El tema usa colores primary (rojo). Para cambiar, edita `tailwind.config.mjs`:
```javascript
colors: {
  primary: {
    400: '#f87171',
    500: '#ef4444',
    600: '#dc2626',
    700: '#b91c1c',
  }
}
```

### Información Personal
Actualiza los siguientes archivos con tu información:
- `src/components/Hero.astro` - Tu nombre y título
- `src/components/About.astro` - Tu descripción personal
- `src/components/Skills.astro` - Tus habilidades y niveles
- `src/components/Projects.astro` - Tus proyectos
- `src/components/Experience.astro` - Tu experiencia laboral
- `src/components/Education.astro` - Tu educación
- `src/components/Contact.astro` - Tu email y redes sociales

## 🚀 Comandos

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Construir para producción
npm run build

# Vista previa de producción
npm run preview
```

## 📱 Responsive Design
El portafolio está completamente optimizado para:
- 📱 Móviles
- 📱 Tablets
- 💻 Desktop
- 🖥️ Pantallas grandes

## 🌐 Despliegue

### Opciones de Hosting:
1. **Vercel** (Recomendado)
   - Conecta tu repositorio de GitHub
   - Deploy automático con cada push

2. **Netlify**
   - Similar a Vercel
   - Excelente para proyectos Astro

3. **GitHub Pages**
   - Gratuito
   - Perfecto para portafolios

## 📊 Optimizaciones Adicionales Recomendadas

### Para Mejor Rendimiento:
1. Comprimir imágenes (usa TinyPNG o similar)
2. Convertir imágenes a WebP
3. Agregar lazy loading a imágenes
4. Minimizar JavaScript y CSS en producción

### Para Mejor SEO:
1. Crear un sitemap.xml
2. Agregar robots.txt
3. Configurar Google Analytics
4. Registrar en Google Search Console

## 🆘 Soporte

Si tienes problemas:
1. Revisa la consola del navegador
2. Verifica que todas las URLs estén actualizadas
3. Asegúrate de tener las dependencias instaladas
4. Revisa que los archivos de imágenes existan

## 📝 Notas Importantes

- El formulario de contacto funciona en modo simulación hasta que configures EmailJS
- Las imágenes de proyectos muestran placeholders hasta que agregues las reales
- El CV debe estar en formato PDF en la carpeta public/
- Todos los enlaces de GitHub y LinkedIn deben actualizarse con tus URLs reales

¡Tu portafolio está listo para impresionar! 🎉
