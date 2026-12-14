# Mapa de Situaciones y Referencias (GitHub Pages + Supabase)

Web colaborativa en tiempo real para organizar categorías conectadas, tablas editables (*Ejemplo de situación* + *Cómo mostrarlo*) y referencias visuales (fotos en Storage privado + links de Pinterest, Instagram, TikTok, etc.).

## Qué trae esta carpeta

- `index.html`: la aplicación completa (mapa conceptual + tablas desplegables + carga/pegado de fotos + login privado + sincronización en vivo).
- `config.js`: **el único archivo que tenés que editar** para conectar tu proyecto de Supabase.
- `supabase-setup.sql`: script que pegás una sola vez en Supabase para crear las tablas, el almacenamiento de fotos y las reglas de seguridad.

---

## Guía paso a paso (5 minutos, 100% gratis y sin tarjeta)

### Paso 1: Crear el proyecto en Supabase
1. Entrá a [supabase.com](https://supabase.com/) y creá una cuenta gratis (podés entrar con GitHub o Google).
2. Hacé clic en **New project**.
3. Elegí un nombre (ej. `mapa-equipo`), poné una contraseña para la base de datos, elegí una región cercana (ej. *South America / São Paulo*) y clic en **Create new project**.
4. Esperá 1–2 minutos a que termine de crearse.

---

### Paso 2: Crear tablas, tiempo real y carpeta de fotos
1. En el menú izquierdo de Supabase, entrá a **SQL Editor** → **New query**.
2. Abrí el archivo `supabase-setup.sql` de esta carpeta, copiá todo su contenido y pegalo en el editor.
3. Hacé clic en **Run** (abajo a la derecha). Debería aparecer `Success`.

---

### Paso 3: Crear los 3 usuarios de tu equipo (y cerrar el registro público)
Para que solo vos y tus 2 colegas puedan entrar a ver y editar el mapa:

1. En el menú izquierdo de Supabase, entrá a **Authentication → Sign In / Providers** (o **Settings**):
   - Desactivá la opción **Allow new users to sign up** (así nadie ajeno puede registrarse) y guardá.
2. Entrá a **Authentication → Users** → **Add user → Create new user**:
   - Creá el usuario con tu email y contraseña (tildá **Auto Confirm User**).
   - Repetí lo mismo para tus 2 colegas (les pasás su email y contraseña para entrar).

---

### Paso 4: Conectar `config.js`
1. En Supabase, andá a **Project Settings** (ícono de engranaje abajo a la izquierda) → **API** (o **Data API / API Keys**).
2. Copiá estos dos datos:
   - **Project URL** (algo como `https://xxxxxxxxxxxx.supabase.co`)
   - **anon / public key** (o *Publishable key* — **nunca** uses la `service_role` ni `secret`)
3. Abrí `config.js` en tu compu y reemplazá los valores de ejemplo:

```js
window.APP_CONFIG = {
  SUPABASE_URL: "https://xxxxxxxxxxxx.supabase.co",
  SUPABASE_ANON_KEY: "tu-clave-anon-publica-aqui",
  BOARD_ID: "equipo-principal",
  APP_TITLE: "Mapa de Situaciones y Referencias"
};
```

> **Tip:** Si querés probar la web en tu computadora antes de subirla, podés abrir `index.html` con doble clic. Mientras `config.js` no tenga las claves reales, funciona en modo local.

---

### Paso 5: Subir a GitHub Pages y compartir el link
No necesitás saber usar Git por consola; podés subirlo desde el navegador:

1. Entrá a [github.com](https://github.com/) y creá un repositorio nuevo (**New repository**).
   - Poné un nombre (ej. `mapa-referencias`).
   - Dejalo en **Public** *(GitHub Pages gratuito requiere repositorio público; igualmente tus datos y fotos están protegidos por el login de Supabase, nadie puede verlos sin usuario y contraseña)*.
   - Clic en **Create repository**.
2. En la pantalla del repositorio nuevo, hacé clic en **uploading an existing file**.
3. Arrastrá **solo estos dos archivos**:
   - `index.html`
   - `config.js`
   *(No hace falta subir `supabase-setup.sql`, aunque tampoco contiene secretos).*
4. Hacé clic en **Commit changes**.
5. Andá a la pestaña **Settings** del repositorio → menú izquierdo **Pages**:
   - En **Source**, elegí **Deploy from a branch**.
   - En **Branch**, elegí `main` y carpeta `/ (root)` → clic en **Save**.
6. En 1–2 minutos, arriba te va a aparecer tu link listo para compartir con tu colega:
   `https://TU-USUARIO.github.io/mapa-referencias/`

---

## Cómo usarlo en el día a día
- **Vista Mapa / Vista Documento**: arriba podés alternar entre el mapa conceptual con flechas y una **vista Documento** ordenada automáticamente según tus conexiones, con índice y edición directa.
- **Exportar a PDF, Markdown o JSON**: desde el botón **Exportar ▾** podés guardar el documento organizado como **PDF** (con fotos y links incluidos), descargarlo o copiarlo en **Markdown (`.md`)** para Notion/Docs, o bajar un respaldo `.json`.
- **Clic en una categoría**: despliega o cierra su tabla editable (cada persona ve abiertas las categorías que quiera sin molestar al otro).
- **Arrastrar categoría**: movés el mapa libremente y se actualiza en vivo para todos.
- **Unir**: clic en *Unir* → clic en origen → clic en destino. Para quitar una flecha, pasá el mouse por encima y tocá la `×`.
- **Fotos**: clic en `+ Foto`, **arrastrá una imagen** sobre la fila, o **pegá una captura con `Ctrl+V`** estando parado en cualquier celda de esa fila.
- **Links**: clic en `+ Link` para pegar URLs de Pinterest, Instagram, TikTok, YouTube o cualquier web.
- **Botón `⤢`**: abre la tabla de una categoría a pantalla completa.
