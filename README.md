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

## URL en producción

**<https://cm.neobrandclub.com>**

También responde en `communitymanager-cc.vercel.app` (URL interna de Vercel).

## Publicar cambios

Ya está todo conectado: **GitHub → Vercel**, con deploy automático.

- Repositorio: <https://github.com/sergiochala96-dotcom/communitymanager-cc>
- Proyecto de Vercel: `communitymanager-cc` (equipo `neobrandclub`)
- Rama de producción: `main`
- DNS: `cm` CNAME → `cname.vercel-dns.com`, gestionado en Builderall

Para publicar una actualización basta con hacer push: Vercel la despliega sola.

```bash
git add . && git commit -m "actualizo textos" && git push
```

No hay build ni dependencias, así que el deploy tarda segundos.

## Píxel de Meta

ID `312253700926950`, en el `<head>` de `index.html`. Dispara **solo `PageView`**.

Los eventos de compra (`InitiateCheckout`, `Purchase`) los disparan **Hotmart y Skool**
con el mismo ID. No los añadas aquí: se duplicarían y ensuciarían la optimización.

El dominio no necesita verificación aparte en Meta: `neobrandclub.com` ya está
verificado y eso cubre sus subdominios. Un subdominio de `vercel.app` **no** se puede
verificar, porque Meta exige nivel eTLD+1.
