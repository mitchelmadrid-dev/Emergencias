# Conectar Bia Dispatcher (Lovable) a GitHub

Guía paso a paso para subir el proyecto a un repositorio **privado** de GitHub con sincronización bidireccional.

> ⚠️ **Importante:** el repo debe ser **privado**. El código contiene webhooks de Slack hardcodeados (`src/config/slack.ts`), API keys de Google Maps, y lógica interna de Bia.

---

## Pre-requisitos

Antes de empezar verifica que tienes:

- [ ] Cuenta de **GitHub** activa (Mitch ya tiene una — `<tu-usuario>`)
- [ ] Sesión iniciada en **Lovable** con tu cuenta de Bia
- [ ] Plan **Lovable Business** (la sincronización con GitHub requiere plan pago — el plan gratuito solo permite exportar como ZIP)
- [ ] Permisos de **Workspace Admin** u **Owner** en Lovable (si no eres admin, solo admins pueden conectar GitHub)

**¿Vas a usar una organización de GitHub o tu cuenta personal?**
- Si Bia tiene una **org de GitHub** (ej. `bia-energy` o similar), úsala — es más limpio para proyectos corporativos.
- Si no, tu cuenta personal está bien. Después puedes transferir el repo a una org sin perder historia.

---

## El flujo tiene 3 pasos distintos (este es el error #1 común)

Mucha gente intenta saltarse pasos o los confunde. **Estos tres tienen que pasar en orden:**

1. **OAuth** — autorizar Lovable para que pueda hablar con tu cuenta de GitHub
2. **GitHub App** — instalar la aplicación de Lovable en tu cuenta/org de GitHub (sin esto Lovable no puede crear repos)
3. **Connect Project** — vincular específicamente tu proyecto de Bia Dispatcher con un repo

Si te saltas el paso 2, todo se ve bien al inicio pero al intentar conectar el proyecto sale error. Por eso fallaba antes posiblemente.

---

## Paso 1: Conectar tu cuenta de Lovable a GitHub (OAuth)

1. Entra a Lovable: `https://lovable.dev/`
2. En el panel **izquierdo**, click en tu **avatar/foto de perfil** (esquina inferior izquierda).
3. Click en **Settings**.
4. En el menú lateral del settings, busca la pestaña **Connectors** (o **Integrations** en algunas versiones).
5. Click en **GitHub** → botón **Connect to GitHub**.
6. Te redirige a GitHub para autorizar. Click en **Authorize lovable.dev**.
7. Te regresa a Lovable con confirmación de cuenta conectada ✓.

> Si ya hiciste OAuth antes y no recuerdas, ve a `https://github.com/settings/applications` — ahí ves todas las apps autorizadas. Si "Lovable" aparece, ya está el OAuth hecho.

---

## Paso 2: Instalar la GitHub App de Lovable

Este es el paso que más se olvida. **Sin esto, Lovable no tiene permiso para crear repos en tu cuenta.**

1. Sigue en **Settings → Connectors → GitHub**.
2. Click en **Connect Project** o **Add organizations**.
3. Te lleva a una página de GitHub que dice "Install Lovable".
4. **Elige dónde instalarla:**
   - **Personal account** (`<tu-usuario>`) — si vas a crear el repo en tu cuenta personal
   - **Organization** (ej. `bia-energy`) — si Bia tiene una org de GitHub y quieres el repo ahí
5. **Repository access:** elige **All repositories** o **Only select repositories** (si eliges "Only select", asegúrate de elegir el repo donde Lovable va a trabajar).
6. Click en **Install**.

> Si elegiste la cuenta equivocada (ej. instalaste en personal pero querías org), no es problema — vuelve a hacer este paso y elige la correcta. Las dos pueden coexistir.

---

## Paso 3: Conectar el proyecto Bia Dispatcher con un repo

Ahora sí, vinculamos el proyecto específico.

**Opción A — Desde el proyecto (más común):**

1. Abre tu proyecto **Bia Dispatcher** en Lovable.
2. Arriba a la derecha, junto al botón **Publish** (azul), busca el ícono de **GitHub** (octocat). Si no lo ves directo, click en el menú **⋯** (tres puntos).
3. Click en **Connect to GitHub** o **Create repository**.

**Opción B — Desde settings del proyecto:**

1. En tu proyecto, ve a **Project settings → Git → GitHub → Add connection**.

**Configurar el repo nuevo:**

Te aparece un diálogo "Create new repository" con estos campos:

| Campo | Qué poner |
|---|---|
| **Owner/Account** | Tu cuenta personal o la org de Bia (la que instalaste en el paso 2) |
| **Repository name** | `bia-dispatcher` (sin espacios, minúsculas) |
| **Visibility** | **🔒 Private** (CRÍTICO — no Public) |

> ✅ Verifica DOS VECES que diga **Private** antes de hacer click en Create. Una vez creado público, aunque lo cambies a privado después, el código pudo haber quedado indexado.

4. Click en **Create repository**.
5. Lovable hace el primer push automáticamente (toma 10-30 segundos).

---

## Verificación: confirmar que quedó bien

Una vez termine el push:

1. Abre **otra pestaña** en tu navegador y entra a `https://github.com/<owner>/bia-dispatcher` (reemplaza `<owner>` por tu usuario o la org).
2. **Confirma estos puntos:**
   - [ ] Junto al nombre del repo dice **🔒 Private**
   - [ ] Ves carpetas como `src/`, `public/`, archivos como `package.json`, `vite.config.ts`, etc.
   - [ ] El archivo `src/config/slack.ts` existe y contiene los webhooks reales (no plantillas).
   - [ ] El archivo `src/config/playbook.ts` existe (el del playbook que ya implementaste).
3. **Si algún punto falla:** desconecta desde Lovable (Settings → Connectors → GitHub → Disconnect), borra el repo en GitHub, y vuelve a hacer los pasos 2 y 3.

---

## Después de conectar: buenas prácticas

### Sync bidireccional (sabe esto)

A partir de ahora:
- Cada cambio que hagas en **Lovable** se commitea automático a `main` en GitHub (segundos después).
- Cada commit que hagas en **GitHub** (desde VS Code, Cursor, web editor) se sincroniza de vuelta a Lovable cuando vuelvas a abrirlo.

> ⚠️ **No edites el mismo archivo en Lovable y GitHub al mismo tiempo** — genera merge conflicts que rompen el deploy. Si vas a tocar un archivo desde GitHub, primero cierra el proyecto en Lovable.

### Usar branches para cambios grandes (recomendado)

Para los pendientes grandes como **Hoja de Vida del Cliente** o **Migración a Metabase**, NO trabajes directo en `main`:

1. En Lovable, busca la opción **Create branch** (suele estar al lado del nombre del proyecto).
2. Crea una branch tipo `feature/metabase-integration`.
3. Trabaja ahí.
4. Cuando esté listo, desde GitHub haces **Pull Request** → revisas el diff → merge a `main`.

Esto te protege producción de cambios que Lovable a veces hace de forma agresiva.

### Si haces cambios desde IDE local

Si en algún momento quieres trabajar fuera de Lovable (VS Code, Cursor):

```bash
git clone https://github.com/<owner>/bia-dispatcher.git
cd bia-dispatcher
npm install
npm run dev
```

Cuando termines:

```bash
git add .
git commit -m "feat: descripción del cambio"
git push origin main
```

Lovable lo recoge automáticamente la próxima vez que abras el proyecto.

---

## Troubleshooting · errores comunes

### ❌ "GitHub App not installed"
**Causa:** te saltaste el Paso 2. **Fix:** vuelve a Settings → Connectors → GitHub → Connect Project → Add organizations → Install.

### ❌ "Wrong organization selected"
**Causa:** instalaste la GitHub App en una cuenta/org distinta a la que estás eligiendo en Lovable. **Fix:** instala la GitHub App también en la cuenta/org correcta, o cambia la selección en Lovable.

### ❌ "Repository already exists"
**Causa:** ya hay un repo con ese nombre. **Fix:** elige otro nombre (ej. `bia-dispatcher-v2`), o ve a GitHub y borra el repo viejo (Settings del repo → Danger Zone → Delete).

### ❌ "Not a workspace admin"
**Causa:** tu rol en Lovable no es Admin u Owner. **Fix:** pide a tu admin en Lovable que te suba el rol, o que conecte él/ella el repo.

### ❌ Merge conflict después de sync
**Causa:** tocaste el mismo archivo en Lovable y GitHub al mismo tiempo. **Fix:** en GitHub abre el archivo conflictivo, resuelve el conflicto manualmente eliminando los marcadores `<<<<<<<`, `=======`, `>>>>>>>`, commitea. Lovable vuelve a sincronizar.

### ❌ El repo se rompió después de renombrarlo
**Causa:** Lovable rastrea el repo por nombre. Si lo renombras en GitHub, se rompe la conexión **permanentemente**. **Fix:** desconecta desde Lovable y reconecta — pero se crea un repo nuevo, no recupera el viejo.

---

## Notas finales

- **Backup:** una vez en GitHub, ya tienes versión de respaldo del proyecto. Si Lovable se cae o algo se daña, puedes clonar el repo y servir el frontend en Vercel/Netlify mientras tanto.
- **Colaboración:** si en el futuro entra otra persona del equipo, agrégala como Collaborator en GitHub (Settings del repo → Collaborators).
- **Secretos:** el repo NO debe contener archivos `.env` con secretos reales. Lovable los maneja por separado. Verifica con `git ls-files | grep env` que no se subió ningún `.env`. Si encuentras alguno con secretos, hay que rotar esas keys y limpiar la historia del repo.

---

**Hecho por Claude para Mitch · Bia Energy**
