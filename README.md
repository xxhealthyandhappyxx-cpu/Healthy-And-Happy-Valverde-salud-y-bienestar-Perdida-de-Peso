# 🌟 Healthy & Happy Valverde

**Transformando vidas a través de la salud, el bienestar y hábitos saludables**

![Healthy & Happy Valverde](images/logo.png)

---

## 📋 Descripción

**Healthy & Happy Valverde** es una plataforma web premium de coaching de salud y bienestar que proporciona:

- ✅ Coaching personalizado online
- ✅ Análisis nutricional gratuito
- ✅ Planes de entrenamiento personalizados
- ✅ Recetas saludables y deliciosas
- ✅ Galería de transformaciones reales
- ✅ Blog con tips y consejos de salud
- ✅ Mentoría exclusiva para alcanzar tus objetivos
- ✅ Página dedicada del Coach Francisco Valverde

**Tagline:** "No es el peso que pierdes, es la vida que ganas"

---

## 🚀 Características Principales

### 🎯 Página Principal (Home)
- **Hero Section:** Bienvenida profesional y llamada a la acción
- **Sobre Nosotros:** Historia y misión de Healthy & Happy Valverde
- **Servicios:** Catálogo de servicios principales
- **Galería de Transformaciones:** Carrusel interactivo con resultados reales
- **Testimonios:** Historias de éxito de clientes
- **Temporizador de Oferta:** Countdown timer para el lanzamiento del libro "El Método Healthy"
- **Sección de Libro:** Pre-orden de "El Método Healthy" a precio especial

### 🎬 Intro/Splash Screen
- Pantalla de introducción profesional de 5 segundos
- Logo animado con corazón rojo ❤️
- Branding premium con gradientes
- Opción de saltar (botón o tecla ESC)
- Auto-redireccionar a la página principal

### 📱 Diseño Responsivo
- Mobile-first approach
- 4 puntos de quiebre responsive (1024px, 768px, 480px, 360px)
- Menú hamburguesa optimizado
- Rendimiento optimizado para todos los dispositivos

### 🎨 Diseño Premium
- Paleta de colores profesional (Rojo #E63946, Verde #2D9E82, Teal #0A5C5C)
- Animaciones suaves y modernas
- Gradientes profesionales
- Efectos de parallax y blur backdrop
- Interfaz intuitiva y accesible

### 📧 Formularios y Modales
- 9+ modales para diferentes servicios
- Integración con WhatsApp, Telegram y Email
- Formularios validados
- UX optimizada

---

## 📁 Estructura del Proyecto

```
pagina-healthy-and-happy/
├── index.html                 # Página de carga/redirección
├── index-home.html            # Página principal (HOME)
├── intro.html                 # Pantalla de introducción (5 segundos)
├── pagina.coach.html          # Página del Coach Francisco Valverde
├── blog.html                  # Blog
├── faq.html                   # Preguntas Frecuentes
├── recetas.html               # Recetas Saludables
├── paginarecetas.html         # Página de recetas
├── manifest.json              # Web App Manifest
├── .gitignore                 # Configuración de Git
├── README.md                  # Este archivo
│
├── css/
│   ├── home-style.css         # Estilos principales (3220 líneas)
│   ├── blog-style.css         # Estilos del blog
│   ├── coach-style.css        # Estilos página del coach
│   ├── faq-style.css          # Estilos FAQ
│   └── recipes-style.css      # Estilos de recetas
│
├── js/
│   ├── home-script.js         # Script principal
│   ├── blog-script.js         # Script del blog
│   ├── coach-script.js        # Script página coach
│   ├── faq-script.js          # Script FAQ
│   └── recipes-script.js      # Script de recetas
│
└── images/
    ├── logo.png               # Logo principal
    ├── logo-favicon.svg       # Favicon SVG
    ├── yo-Francisco-valverde.png # Foto del Coach
    ├── Libro-el-metodo-healthy.png # Portada del libro
    ├── transformacion-fitness.png  # Imagen podcast
    ├── carruselimagenes/      # Galería de transformaciones (19 imágenes)
    └── fotospaginacoach/      # Fotos de la página del coach
```

---

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Estilos avanzados (Flexbox, Grid, Animaciones, Gradientes)
- **JavaScript Vanilla** - Sin dependencias externas
- **Font Awesome 6.4** - Iconos profesionales
- **Web App Manifest** - Soporte PWA
- **SEO Optimizado** - Schema.org markup, meta tags

---

## 🎯 Paleta de Colores

| Color | Hex | Uso |
|-------|-----|-----|
| Rojo Principal | `#E63946` | CTAs, acentos, tagline |
| Verde Acento | `#2D9E82` | Botones, títulos |
| Teal Secundario | `#0A5C5C` | Fondos, énfasis |
| Blanco | `#FFFFFF` | Fondos, texto |
| Gris Oscuro | `#1a1a1a` | Fondos, texto |

---

## 📱 Puntos de Quiebre Responsive

- **Desktop:** 1024px en adelante
- **Tablet:** 768px a 1023px
- **Móvil Mediano:** 480px a 767px
- **Móvil Pequeño:** Hasta 479px

---

## 🚀 Cómo Usar

### Opción 1: Abrirlo Localmente
1. Descarga los archivos del repositorio
2. Abre `index.html` en tu navegador (irá a `intro.html` primero)
3. Espera 5 segundos o presiona ESC para ir a la página principal

### Opción 2: Servidor Local (Recomendado)
```bash
# Con Python 3
python -m http.server 8000

# Con Python 2
python -m SimpleHTTPServer 8000

# Con Node.js (si tienes http-server instalado)
http-server
```

Luego accede a `http://localhost:8000`

### Opción 3: Desplegar en GitHub Pages
1. Crea un repositorio en GitHub
2. Sube los archivos
3. Ve a Settings > Pages
4. Selecciona `main` como rama de origen
5. ¡Tu sitio estará disponible en `https://tuusuario.github.io/turepositorio`

---

## 🔧 Configuración

### Manifest.json
El archivo `manifest.json` contiene:
- Nombre y descripción de la app
- Iconos para PWA
- Colores de tema
- Atajos de aplicación

### Meta Tags SEO
El proyecto incluye:
- Open Graph tags (Facebook/LinkedIn)
- Twitter Card tags
- Schema.org JSON-LD markup
- Meta tags de descripción y palabras clave

---

## ✨ Características Destacadas

### ✅ Intro Animada (5 segundos)
- Logo con animación de escala
- Gradiente de texto profesional
- Barra de progreso animada
- Botón para saltar
- Soporte para tecla ESC

### ✅ Menú Responsivo
- Hamburguesa optimizada (single-click)
- Menú con submenús multi-nivel
- Indicador de página activa
- Efectos hover suave

### ✅ Formularios Inteligentes
- Integración con WhatsApp
- Integración con Telegram
- Envío por Email
- Validación de campos

### ✅ Galería de Transformaciones
- Carrusel interactivo
- Transiciones suaves
- Navegación con flechas y puntos
- Responsive

### ✅ Testimonios
- Carrusel automático
- Puntuación de estrellas
- Autores identificados
- Scroll automático

### ✅ Countdown Timer
- Temporizador de oferta limitada
- Formato DD:HH:MM:SS
- Banner de descuento destacado
- Decoración animada

---

## 📞 Canales de Contacto

- **WhatsApp:** Integración directa en formularios
- **Telegram:** Grupo privado "Salud Total en Telegram"
- **Instagram:** [@franciscovalverdehealthy](https://www.instagram.com/franciscovalverdehealthy/)
- **Facebook:** [Healthy & Happy Valverde](https://www.facebook.com/profile.php?id=61553611847276)
- **YouTube:** [Channel](https://www.youtube.com/channel/UCzFf0IwPmInYgsFFQ-fvfRw)
- **TikTok:** [@healthyandhappyvalverde](https://www.tiktok.com/@healthyandhappyvalverde)
- **Podcast:** [Transformación Fitness en Spotify](https://open.spotify.com/show/3GxyeYXVj1YRKqYBv7h8an)

---

## 📊 Optimización y Performance

- Imágenes optimizadas (PNG comprimido)
- CSS minificado y modular
- JavaScript sin dependencias externas
- Lazy loading de imágenes
- Preload de recursos críticos
- Meta viewport configurada correctamente

---

## 🔒 Seguridad

- HTTPS recomendado en producción
- Formularios con validación cliente-side
- Links externos con `target="_blank"` y `rel="noopener noreferrer"`
- No hay datos sensibles almacenados localmente

---

## 📝 Licencia

Este proyecto es de Francisco Valverde - Healthy & Happy Valverde. Todos los derechos reservados © 2025.

Para uso comercial o modificaciones, contacta con: [Tu email de contacto]

---

## 🎓 Autor

**Francisco Valverde**
- Health Coach & Mentor
- Fundador de Healthy & Happy Valverde
- Especialista en Transformación Personal y Bienestar

---

## 📞 Soporte

Si tienes preguntas o necesitas ayuda:
1. Abre un issue en GitHub
2. Contacta vía WhatsApp/Telegram (enlaces en la página)
3. Envía un email a través del formulario de contacto

---

## 🎉 Gracias por visitarnos

**"No es el peso que pierdes, es la vida que ganas"**

Únete a nuestra comunidad y comienza tu transformación hoy mismo. 💪❤️

---

**Última actualización:** Enero 2026  
**Versión:** 2.0  
**Estado:** ✅ Listo para producción
