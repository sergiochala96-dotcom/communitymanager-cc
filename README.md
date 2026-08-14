# Landing — Curso Community Manager en 15 Días

Landing page de una sola página (`index.html`), sin dependencias ni build. Paleta azul/blanco.

## Qué hay que personalizar antes de publicar

| Qué | Dónde | Estado |
|---|---|---|
| **Testimonios** | sección `id="testimonios"` | ⚠️ Son marcadores. Pega tus testimonios reales y borra la clase `ph` y los `<span class="ph-note">`. |
| Enlace de pago | busca `pay.hotmart.com` (4 apariciones) | ✅ Ya apunta a tu checkout `J66637401D`. |
| Videos | busca `fast.wistia.net` (2 apariciones) | ✅ Son los videos originales de tu página. |
| Nombres de los 5 pasos del Pentágono | sección `id="metodo"` | ⚠️ Diagnóstico / Estrategia / Contenido / Comunidad / Conversión — cámbialos si en tu curso se llaman distinto. |
| Email de contacto | `hola@neobrandclub.com` | ✅ |
| Imagen para redes (OG) | `<meta property="og:image">` | ⚠️ Falta. Añade una imagen 1200×630 en `/assets` y enlázala. |
| Pixel de Meta / Google Analytics | antes de `</head>` | ⚠️ No incluido. |

Los iconos, el pentágono y el certificado son SVG/CSS: no dependen de imágenes externas, así que
la página carga rápido y nada se rompe. Si quieres fotos reales (tu foto, capturas de la
plataforma, capturas de WhatsApp), crea una carpeta `assets/` y reemplaza los bloques SVG por `<img>`.

## Ver en local

Doble clic en `index.html`. No hay build ni dependencias.

## Publicar en GitHub + Vercel

En este equipo hay **git**, pero no Node ni GitHub CLI, así que el repo se crea desde la web.

**1. Crea el repositorio vacío** en <https://github.com/new>
(nombre sugerido: `landing-community-manager`, **sin** README ni .gitignore).

**2. Sube el código** (el commit inicial ya está hecho):

```bash
git remote add origin https://github.com/TU-USUARIO/landing-community-manager.git
git push -u origin main
```

**3. Deploy en Vercel:** entra a <https://vercel.com/new>, importa el repo y deja
**Framework Preset: Other**, sin *Build Command* ni *Output Directory*. Pulsa **Deploy**.

A partir de ahí, cada `git push` a `main` vuelve a desplegar solo:

```bash
git add . && git commit -m "actualizo textos" && git push
```

### Alternativa sin GitHub

En <https://vercel.com/new> hay una opción para arrastrar la carpeta directamente.
Sirve para publicar rápido, pero pierdes el deploy automático.
