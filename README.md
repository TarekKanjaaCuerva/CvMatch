# AnalizaCV (CVMatch)

Web gratuita en español que compara un currículum con una oferta de trabajo y devuelve:

- una **puntuación de compatibilidad** (0-100),
- las **palabras clave** que ya tienes y las que te faltan (útil para los filtros ATS),
- un **análisis** y **recomendaciones** concretas para mejorar el CV,

y además incluye un **generador de CV con IA** y un **blog** con guías de búsqueda de empleo.

**Web en producción:** https://analizacv.com

---

## Qué hace

| Parte | Descripción |
|---|---|
| Analizador de CV | Pegas el texto de tu CV (o subes un PDF) y la descripción de la oferta. Una función en el servidor llama a la API de Anthropic (Claude) y devuelve el análisis en JSON. |
| Generador de CV | Formulario de 4 pasos (datos básicos, experiencia y prácticas, habilidades y extras, tono). Genera el texto de un CV listo para copiar o descargar. La experiencia laboral es opcional. |
| Blog | 20 artículos estáticos sobre CV, entrevistas, LinkedIn y salarios. |
| Páginas informativas | Cómo funciona, preguntas frecuentes, quiénes somos, contacto y política de privacidad. |

No hay registro de usuarios ni base de datos. Los CVs y las ofertas no se guardan en el servidor: se envían a la API de Anthropic para procesarlos y se descartan al terminar la petición.

---

## Cómo está montado

```
Navegador  ──POST /api/analyze──▶  Función serverless (Vercel)  ──▶  API de Anthropic
 (HTML/JS)  ◀────── JSON ────────   · límite de uso por IP            (clave en variable
                                    · construye el prompt               de entorno)
                                    · valida y devuelve el resultado
```

- **Frontend:** HTML, CSS y JavaScript sin framework. Las páginas son estáticas.
- **Backend:** dos funciones serverless de Node.js en `api/`. Vercel las ejecuta solo cuando alguien las llama.
- **IA:** API de Anthropic (Messages). El modelo se define en una constante al principio de cada función.
- **Hosting:** Vercel. Cada `push` a GitHub publica la web automáticamente.
- **Seguridad de la clave:** la clave de la API **nunca está en el repositorio**. Vive en una variable de entorno de Vercel, por eso la llamada a la IA se hace desde el servidor y no desde el navegador.

### Estructura del repositorio

```
.
├── api/
│   ├── analyze.js          # POST /api/analyze: analiza CV vs oferta
│   └── generate-cv.js      # POST /api/generate-cv: genera un CV
├── public/                 # Todo lo que se sirve como web estática
│   ├── index.html          # Página principal (analizador)
│   ├── generar-cv/
│   ├── blog/               # Índice + una carpeta por artículo
│   ├── como-funciona/
│   ├── faq/
│   ├── quienes-somos/
│   ├── contacto/
│   ├── privacidad/
│   ├── sitemap.xml
│   ├── robots.txt
│   └── favicon.ico
├── package.json            # { "type": "module" } para usar import/export en las funciones
├── vercel.json             # Carpeta de salida y URLs limpias
└── README.md
```

Cada página es una carpeta con su propio `index.html` (por ejemplo `public/faq/index.html`). Así la URL `/faq` carga directamente, sin redirecciones, que era lo que impedía a Google indexar algunas páginas.

---

## La API

### `POST /api/analyze`

**Cuerpo (JSON):**

| Campo | Tipo | Obligatorio | Descripción |
|---|---|---|---|
| `jobText` | string | sí | Descripción de la oferta de trabajo |
| `cvText` | string | uno de los dos | Texto del CV |
| `pdfBase64` | string | uno de los dos | CV en PDF codificado en base64 |

**Respuesta correcta (200):**

```json
{
  "score": 72,
  "keywords_present": ["React", "TypeScript"],
  "keywords_missing": ["GraphQL", "Jest"],
  "analysis": "Texto del análisis...",
  "improvements": "Recomendaciones...",
  "remaining": 3
}
```

**Errores:** `400` faltan datos, `429` límite de uso superado, `500` fallo al llamar a la IA o al leer su respuesta.

### `POST /api/generate-cv`

Recibe los datos del formulario (`nombre`, `puesto`, `experiencia`, `practicas`, `formacion`, `habilidades`, `idiomas`, `certificados`, `proyectos`, `concursos`, `voluntariado`, `logros`, `tono`). Solo `nombre` y `puesto` son obligatorios. Devuelve `{ "cv": "texto del CV", "remaining": n }`.

### Cómo se obtiene un resultado fiable de la IA

El prompt pide a la IA que responda **solo con un JSON** con una estructura fija. El servidor extrae el JSON de la respuesta y lo parsea. Para los PDF no se extrae el texto a mano: se envían a la API como un bloque `document` en base64.

---

## Límites de uso

Para evitar abusos y controlar el gasto:

- `/api/analyze`: máximo **4 peticiones por hora y por IP**.
- `/api/generate-cv`: máximo **3 peticiones por hora y por IP**.
- Al superar el límite se devuelve `429` y la web muestra un aviso con los minutos que faltan.
- Recomendado: poner además un **límite de gasto mensual** en la consola de Anthropic.

---

## Instalar tu propia copia

### Requisitos

- Cuenta en [GitHub](https://github.com), en [Vercel](https://vercel.com) y en [Anthropic Console](https://console.anthropic.com) con algo de saldo.

### Pasos

1. **Consigue una clave de API.** En la consola de Anthropic: *API Keys → Create Key*. Cópiala (empieza por `sk-ant-`).
2. **Haz un fork o sube este repositorio** a tu cuenta de GitHub.
3. **Importa el proyecto en Vercel:** *Add New Project*, elige el repositorio y pulsa *Deploy*.
4. **Añade la variable de entorno** en Vercel: *Settings → Environment Variables*:
   - Name: `ANTHROPIC_API_KEY`
   - Value: tu clave
5. **Vuelve a desplegar** (*Deployments → ⋯ → Redeploy*) para que la función lea la clave.
6. Abre la URL que te da Vercel y prueba un análisis.

### Antes de publicar tu copia: cambia los datos personales

En el código hay identificadores míos que debes sustituir por los tuyos o borrar:

- **Google Analytics** (`G-XRZ2ZWPS6L`) en el `<head>` de las páginas.
- **Google AdSense** (`ca-pub-...`) en el `<head>` de las páginas.
- **Adsterra** (script en `public/index.html`), si lo mantienes.
- Dominio `analizacv.com` en `canonical`, `sitemap.xml`, `robots.txt` y etiquetas Open Graph.
- Correos de contacto en `contacto/` y `privacidad/`.
- Textos legales: la política de privacidad es la de este sitio, adáptala al tuyo.

### Probar en local

```bash
npm i -g vercel
vercel dev
```

Crea un archivo `.env.local` con `ANTHROPIC_API_KEY=tu_clave` (está en `.gitignore`, no lo subas). La web quedará en `http://localhost:3000`.

---

## Costes

- **Vercel:** gratis en el plan Hobby para un proyecto de este tamaño.
- **Anthropic:** pagas por uso. Cada análisis cuesta unos céntimos como mucho; consulta los precios actuales en la web de Anthropic y revisa tu consumo en *Console → Usage*.

---

## Limitaciones conocidas y mejoras previstas

Es un proyecto personal construido para aprender y publicado en producción. Estas son las decisiones que se tomaron por rapidez y lo que se mejoraría:

| Limitación actual | Mejora prevista |
|---|---|
| El límite de uso se guarda en la memoria de la función, así que se reinicia con cada despliegue y no se comparte entre instancias. | Guardarlo en un almacén externo (por ejemplo Redis). |
| El nombre del modelo está escrito en el código. Cuando Anthropic retira un modelo, la web deja de funcionar hasta que se cambia (ya ocurrió con Sonnet 4). | Moverlo a una variable de entorno. |
| No se valida el tamaño ni el contenido de lo que envía el usuario (PDFs muy grandes, textos enormes). | Validar longitud y tamaño antes de llamar a la IA. |
| Un usuario puede escribir instrucciones dentro de su CV para intentar manipular a la IA (*prompt injection*). | Separar claramente datos e instrucciones y validar la salida. |
| Si la IA devuelve un JSON mal formado, la petición falla sin reintentar. | Validar el esquema de la respuesta y reintentar una vez. |
| CORS abierto a cualquier origen. | Restringirlo a `analizacv.com`. |
| Sin tests automáticos y sin TypeScript. | Tests de las funciones y migración del backend a TypeScript. |

---

## Tecnologías

HTML5 · CSS3 · JavaScript · Node.js (funciones serverless) · Vercel · API de Anthropic (Claude) · Google Search Console · Google Analytics

## Privacidad

Esta web no guarda los CVs ni las ofertas que se analizan. El texto se envía a la API de Anthropic para generar el resultado, lo que se explica en la [política de privacidad](https://analizacv.com/privacidad).

## Autor

Tarek Kanjaa Cuerva
