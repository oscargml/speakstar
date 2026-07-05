# HablaEstrella / SpeakStar — App de Terapia del Habla 🌟

App bilingüe (español/inglés) de terapia del habla para niños de 4 a 10 años. PWA estática — sin backend, sin dependencias, sin recolección de datos. Desplegada en **https://speakstar-lake.vercel.app**.

---

## 📦 Estructura

```
speakstar/
├── index.html          ← La app completa (UI + contenido + lógica, inline)
├── manifest.json       ← PWA config (instalable, TWA-ready)
├── sw.js               ← Service worker (offline + updates)
├── icon-*.png          ← Íconos
├── privacy.html        ← Política de Privacidad (COPPA/Families)
├── terms.html          ← Términos de Uso
├── sitemap.xml         ← SEO (URLs absolutas)
├── robots.txt
├── vercel.json         ← Headers (assetlinks, sw.js no-cache)
├── .well-known/
│   └── assetlinks.json ← Digital Asset Links para la TWA de Play Store
└── articulos/          ← Blog SEO para padres (8 artículos + hub + style.css)
```

## 🔒 Privacidad (por diseño)

- **Cero datos fuera del dispositivo**: el reconocimiento de voz usa la Web Speech API del navegador y la puntuación (1–3 estrellas) se calcula localmente comparando la transcripción con la palabra objetivo (distancia de Levenshtein).
- **Sin analítica, sin publicidad, sin cookies** dentro de la app. No agregues GA/AdSense a `index.html`: la app es contenido dirigido a niños (Play Families / COPPA).
- El progreso vive en `localStorage`.

## 📱 Publicar en Google Play (TWA)

1. **Genera el paquete Android** con [Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap) o [PWABuilder](https://www.pwabuilder.com) apuntando a `https://speakstar-lake.vercel.app`. Usa el mismo `package_name` que está en `.well-known/assetlinks.json`.
2. **Sube el `.aab`** a Play Console y activa **Play App Signing**.
3. **Copia la huella SHA-256** desde Play Console → *Test and release → Setup → App integrity → App signing key certificate* y pégala en `.well-known/assetlinks.json` (reemplaza `REPLACE_WITH_PLAY_CONSOLE_SHA256_FINGERPRINT`). Redeploy en Vercel. Sin esto, la app abre con la barra de URL del navegador.
4. **Declaraciones en Play Console**:
   - *Target audience*: incluye niños → entra al programa **Designed for Families**.
   - *Data safety*: declara "No se recopilan datos" (es verdad: todo es local).
   - *Privacy policy URL*: `https://speakstar-lake.vercel.app/privacy.html`
   - Permiso de micrófono: se solicita en el navegador/TWA al usarlo; explica en la ficha que el audio se procesa localmente.
5. Ficha de la tienda: capturas en modo retrato, categoría Educación.

## 💰 Monetización (sin violar políticas)

La app es contenido infantil (Play Families): **nada de AdSense ni rastreadores dentro de la app**. Rutas seguras:

1. **Web (fuera de la app de Play)**: AdSense/afiliados **solo en `articulos/`** para tráfico web orgánico de padres, con consent banner. Nunca dentro del scope que empaqueta la TWA — si activas ads, sepáralos a otro dominio (ej. `blog.hablaestrella.com`) o suprime los ads cuando el referrer sea `android-app://`.
2. **Guía digital para padres** (PDF/ebook de ejercicios de logopedia) vendida vía Gumroad **solo desde la web**, no enlazada dentro de la app de Play (los bienes digitales vendidos in-app requieren Play Billing).
3. **Premium unlock vía Play Billing** (fase 2): más categorías de sonidos/niveles usando la Digital Goods API en la TWA — compatible con Families si la compra está detrás de una puerta parental.
4. **B2B**: licencias para logopedas, escuelas y clínicas (dashboard de progreso multi-alumno como servicio aparte).

## ✏️ Modificar contenido

Todo el contenido (categorías de sonidos, trabalenguas, frases y traducciones) está inline en `index.html` (constantes `CATEGORIES`, `TWISTERS`, `SENTENCES`, `T`). Para agregar una palabra: busca la categoría y añade `{w:'palabra', e:'🎯'}`.

Para agregar un artículo SEO: copia uno de `articulos/`, actualiza título/meta/canonical, añádelo a `articulos/index.html` y a `sitemap.xml`.

## 📧 Contacto

oscargml@gmail.com
