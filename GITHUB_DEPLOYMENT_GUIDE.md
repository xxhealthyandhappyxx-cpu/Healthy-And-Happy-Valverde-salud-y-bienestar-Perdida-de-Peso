# INSTRUCCIONES PARA SUBIR A GITHUB

## Paso 1: Preparar el repositorio local
```bash
cd "C:\Users\pacoz\Desktop\pagina healthy and happy terminada y lista para subir a github"
git init
git add .
git commit -m "Initial commit: Healthy & Happy Valverde website v2.0"
```

## Paso 2: Crear repositorio en GitHub
1. Ve a https://github.com/new
2. Nombre del repositorio: `healthy-happy-valverde` (o el nombre que prefieras)
3. Descripción: "Plataforma de coaching de salud y bienestar - Website profesional de Healthy & Happy Valverde"
4. Selecciona `Public` (para que sea visible)
5. NO inicialices con README (ya lo tenemos)
6. Haz clic en "Create repository"

## Paso 3: Conectar el repositorio remoto
```bash
git remote add origin https://github.com/TU_USUARIO/healthy-happy-valverde.git
git branch -M main
git push -u origin main
```

## Paso 4: Configurar GitHub Pages
1. Ve a tu repositorio en GitHub
2. Haz clic en "Settings" (⚙️)
3. En el menú lateral, busca "Pages"
4. Bajo "Source", selecciona `main` como rama
5. Haz clic en "Save"
6. Tu sitio estará disponible en: `https://TU_USUARIO.github.io/healthy-happy-valverde`

## Paso 5: Verificar el despliegue
- GitHub tardará 1-2 minutos en desplegar
- Ve a tu repositorio y busca el ícono 🟢 "Deployments"
- O accede directamente a `https://TU_USUARIO.github.io/healthy-happy-valverde`

## Estructura de carpetas que sube a GitHub:
```
healthy-happy-valverde/
├── index.html
├── intro.html
├── index-home.html
├── pagina.coach.html
├── blog.html
├── faq.html
├── recetas.html
├── manifest.json
├── .gitignore
├── README.md
├── css/
├── js/
└── images/
```

## Actualizar cambios futuros
```bash
# Desde la carpeta del proyecto:
git add .
git commit -m "Descripción de cambios"
git push origin main
```

## Notas importantes:
- ✅ Ya está todo limpio (sin archivos de desarrollo)
- ✅ .gitignore está configurado
- ✅ README.md profesional incluido
- ✅ manifest.json optimizado
- ✅ Todos los links relativos funcionarán
- ✅ Sin errores de HTML, CSS o JS
- ✅ Responsivo en todos los dispositivos
- ✅ Optimizado para SEO

## Solucionar problemas comunes:

### Los estilos no carga en GitHub Pages
Solución: Asegúrate de que los paths en HTML sean relativos (sin `/`)
✅ Correcto: `<link rel="stylesheet" href="css/home-style.css">`
❌ Incorrecto: `<link rel="stylesheet" href="/css/home-style.css">`

### Las imágenes no se ven
Solución: Usa paths relativos sin barras al inicio
✅ Correcto: `<img src="images/logo.png">`

### El sitio no aparece en GitHub Pages
- Espera 2-3 minutos
- Recarga la página de Settings > Pages
- Verifica que la rama `main` esté seleccionada
- Comprueba que el repositorio sea público

---

**¡Tu sitio Healthy & Happy Valverde estará listo para el mundo en minutos!** 🌍✨
