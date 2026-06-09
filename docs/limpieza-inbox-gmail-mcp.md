# Limpieza de inboxes con Google Workspace MCP

Guía para conectar tu Cursor de escritorio a Gmail + Google Sheets usando el
MCP [`taylorwilsdon/google_workspace_mcp`](https://github.com/taylorwilsdon/google_workspace_mcp)
(paquete PyPI `workspace-mcp`), y los prompts listos para ejecutar el flujo de
limpieza: **jalar → clasificar → escribir en Sheets → (tras tu aprobación) actuar**.

> **Importante:** este flujo se corre en **tu Cursor de escritorio**, no en el
> Cloud Agent. El Cloud Agent no puede autenticar ni usar este MCP (aparece como
> `needsAuth`). El permiso para leer correo en volumen lo das tú con tus propias
> credenciales OAuth de Google.

---

## Parte 1 — Instalación del MCP

### 1.0 Requisitos previos

- Python 3.10+
- [`uv` / `uvx`](https://github.com/astral-sh/uv). Instálalo con:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- Una cuenta de Google con acceso a [Google Cloud Console](https://console.cloud.google.com/).

### 1.1 Crear el proyecto en Google Cloud

1. Entra a [console.cloud.google.com](https://console.cloud.google.com/).
2. Arriba, abre el selector de proyectos → **New Project** → ponle nombre
   (ej. `inbox-cleanup`) → **Create**.

### 1.2 Habilitar las APIs

En **APIs & Services → Library**, habilita (Enable) estas tres (son las que
necesita el flujo):

- [Gmail API](https://console.cloud.google.com/flows/enableapi?apiid=gmail.googleapis.com)
- [Google Sheets API](https://console.cloud.google.com/flows/enableapi?apiid=sheets.googleapis.com)
- [Google Drive API](https://console.cloud.google.com/flows/enableapi?apiid=drive.googleapis.com) *(necesaria para crear/guardar la hoja)*

### 1.3 Configurar la pantalla de consentimiento OAuth

1. **APIs & Services → OAuth consent screen**.
2. User Type: **External** → **Create**.
3. Llena lo mínimo (nombre de app, tu correo de soporte y de contacto).
4. En **Test users**, agrega **TODAS las cuentas de Gmail** que vas a limpiar
   (tus 5–6 buzones). Si la app queda en modo *Testing*, solo los test users
   pueden autorizar; por eso debes listarlas aquí.
5. Guarda.

### 1.4 Crear las credenciales OAuth

1. **APIs & Services → Credentials → Create Credentials → OAuth client ID**.
2. Application type: **Desktop app** (cliente PKCE público; no requiere redirect URIs).
3. **Create** → copia el **Client ID** (y el **Client Secret** si aparece).

### 1.5 Configurar el MCP en Cursor

Edita el archivo de configuración MCP de Cursor:

- Global: `~/.cursor/mcp.json`
- Por proyecto: `.cursor/mcp.json`

Agrega este servidor (rellena tu Client ID / Secret y tu correo principal):

```json
{
  "mcpServers": {
    "google_workspace": {
      "command": "uvx",
      "args": [
        "workspace-mcp",
        "--tool-tier", "extended",
        "--tools", "gmail", "sheets", "drive"
      ],
      "env": {
        "GOOGLE_OAUTH_CLIENT_ID": "TU_CLIENT_ID.apps.googleusercontent.com",
        "GOOGLE_OAUTH_CLIENT_SECRET": "TU_CLIENT_SECRET",
        "USER_GOOGLE_EMAIL": "tu-correo-principal@gmail.com",
        "OAUTHLIB_INSECURE_TRANSPORT": "1"
      }
    }
  }
}
```

Notas:

- Usamos el **tier `extended`** a propósito: incluye `modify_gmail_message_labels`,
  `manage_gmail_label` y `manage_gmail_filter`, necesarios para las acciones
  (archivar / etiquetar / marcar como spam / leído).
- `OAUTHLIB_INSECURE_TRANSPORT=1` permite el callback OAuth local en desarrollo.
- No uses `uvx` para `workspace-cli` (hay un paquete homónimo abandonado en PyPI);
  pero para el **servidor** `workspace-mcp` sí es el paquete correcto.

Después de guardar, recarga Cursor: `Cmd/Ctrl+Shift+P → "Reload Window"`.

### 1.6 Autenticar cada buzón

1. En el chat de Cursor, pide algo simple como
   *"lista mis etiquetas de Gmail"*. La primera vez se abrirá el navegador para
   el consentimiento de Google.
2. Inicia sesión con el **primer** buzón y acepta los permisos.
3. Repite para **cada** cuenta: pídele al asistente que trabaje con
   `user_google_email = "otra-cuenta@gmail.com"` y volverá a abrir el flujo OAuth
   para esa cuenta. Los tokens se guardan por correo en
   `~/.google_workspace_mcp/credentials`.

Verifica que aparezcan las herramientas (`search_gmail_messages`,
`get_gmail_messages_content_batch`, `modify_gmail_message_labels`,
`create_spreadsheet`, `modify_sheet_values`, etc.).

---

## Parte 2 — Prompt FASE 1 (jalar → clasificar → Sheet)

Pega esto en tu Cursor de escritorio (ajusta la lista de correos):

```text
Quiero limpiar mis buzones de Gmail. Usa el MCP google_workspace.

Buzones (user_google_email):
- cuenta1@gmail.com
- cuenta2@gmail.com
- cuenta3@gmail.com
- cuenta4@gmail.com
- cuenta5@gmail.com

Para CADA buzón:
1. Usa search_gmail_messages con query "is:unread in:inbox" y max_results 50.
   Si hace falta, pagina hasta juntar ~50 no leídos por cuenta.
2. Trae el contenido con get_gmail_messages_content_batch (remitente, asunto,
   fecha, snippet y la cabecera List-Unsubscribe si existe).
3. Clasifica cada correo con estos campos:
   - cuenta            (a qué buzón pertenece)
   - remitente
   - asunto
   - fecha
   - clasificacion     (spam / no_spam)  -> usa la marca de Gmail + heurística
   - tipo              (newsletter / promocion / transaccional / personal / social / otro)
   - accion_sugerida   (mantener / archivar / etiquetar / marcar_leido / marcar_spam / dar_de_baja)
   - tiene_unsubscribe (si / no)
   - link_unsubscribe  (URL del List-Unsubscribe o del cuerpo, si la hay)
   - message_id        (para poder ejecutar acciones después)
   - aprobado          (déjalo VACÍO; lo lleno yo)

Al terminar:
- Crea un Google Sheet nuevo llamado "Limpieza Inbox" con create_spreadsheet.
- Escribe una fila de encabezados con esos campos y una fila por correo
  usando modify_sheet_values.
- Pásame el enlace de la hoja. NO ejecutes ninguna acción todavía.
```

Revisa la hoja. En la columna **`aprobado`** escribe `si` en las filas cuya
`accion_sugerida` apruebas (deja vacío o `no` las que no).

---

## Parte 3 — Prompt FASE 2 (ejecutar acciones tras tu aprobación)

Cuando ya hayas marcado la hoja, pega esto:

```text
Ya aprobé la hoja "Limpieza Inbox". Lee de nuevo sus filas con read_sheet_values.

Para cada fila donde aprobado = "si", ejecuta la accion_sugerida con el
message_id y la cuenta correspondiente, usando modify_gmail_message_labels:
- archivar      -> quita la etiqueta INBOX
- marcar_leido  -> quita la etiqueta UNREAD
- marcar_spam   -> agrega SPAM y quita INBOX
- etiquetar     -> agrega la etiqueta indicada (créala con manage_gmail_label si no existe)
- mantener      -> no hagas nada
- dar_de_baja   -> NO hagas clic automático. Déjame el link_unsubscribe a la
                   mano para abrirlo yo (ver nota de limitaciones).

No toques las filas sin aprobar. Al final, dame un resumen de cuántos correos
procesaste por cuenta y por tipo de acción.
```

---

## Limitaciones honestas

- **Unsubscribe no es automático y seguro.** No existe una acción "darse de baja"
  confiable vía MCP/API. Lo correcto es extraer el enlace de baja
  (`List-Unsubscribe`) a la hoja para que tú lo abras con un clic. Auto-clicar
  enlaces de baja puede confirmarle al spammer que tu correo está activo.
- **Volumen:** `search_gmail_messages` admite `max_results` alto y hay
  `get_gmail_messages_content_batch`, así que 50/buzón es factible (a diferencia
  de Zapier, que devolvía 1–2).
- **Solo Google/Gmail.** Este MCP no funciona con Outlook/iCloud u otros.
- **Modo Testing de OAuth:** mientras la app esté en *Testing*, solo las cuentas
  agregadas como *test users* podrán autorizar.
- **Clasificación de spam:** por defecto se apoya en la marca de Gmail +
  heurística (remitente, presencia de `List-Unsubscribe`, marcadores de envío
  masivo). Para un juicio de contenido más fino haría falta una capa LLM extra.
