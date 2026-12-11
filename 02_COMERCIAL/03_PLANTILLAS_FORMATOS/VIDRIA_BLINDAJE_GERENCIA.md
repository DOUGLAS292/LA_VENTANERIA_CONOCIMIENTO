# Blindaje del repaso VidrIA — pasos en el computador GERENCIA

Por qué se paraba: los repasos de hoy terminaron con "run `claude auth login`" y
"mantén Chrome visible y sin minimizar": la sesión de Claude Code caducó (login
interactivo) y los permisos de Chrome se pedían en cada corrida. Esto lo cambia
de raíz. Hay pasos que solo puede hacer Douglas (login en el navegador y permisos
en Chrome): ningún asistente en la nube los puede hacer por él.

## A. Token de larga duración (una sola vez, ~5 minutos)

En PowerShell, en GERENCIA:

```powershell
claude setup-token
```

Se abre el navegador; inicie sesión con la cuenta de Claude y autorice. Al final
muestra un token que empieza por `sk-ant-oat01-...`. Cópielo (no lo pegue en chats
ni en el repositorio). Luego, en la misma PowerShell:

```powershell
[Environment]::SetEnvironmentVariable("CLAUDE_CODE_OAUTH_TOKEN", "PEGUE_AQUI_EL_TOKEN", "User")
```

Cierre y vuelva a abrir Claude Code / la app de escritorio para que tome la
variable. Verifique con `claude -p "responde: ok"`.

El token dura aproximadamente un año: queda un recordatorio para renovarlo
(`claude setup-token` otra vez) antes de que venza.

## B. Permisos de Claude Code (sin preguntar en cada repaso)

Archivo `C:\Users\usuario\.claude\settings.json` — agregar dentro de
`"permissions"` (si ya existe `allow`, solo sumar las líneas):

```json
{
  "permissions": {
    "allow": [
      "mcp__claude-in-chrome",
      "Read(D:\\01 EMPRESAS\\LA VENTANERIA - MULTICONFORT\\COTIZACIONES\\_AUTOMATIZACION\\**)",
      "Edit(D:\\01 EMPRESAS\\LA VENTANERIA - MULTICONFORT\\COTIZACIONES\\_AUTOMATIZACION\\**)",
      "Read(C:\\Users\\usuario\\Desktop\\05 VIDRIA - DouGlass\\**)",
      "Edit(C:\\Users\\usuario\\Desktop\\05 VIDRIA - DouGlass\\**)"
    ]
  }
}
```

(La primera pareja es la carpeta de archivos de Licify; ajuste la ruta de la carpeta de VidrIA si es otra.)
`mcp__claude-in-chrome` autoriza todas las herramientas de la extensión de Chrome.

## C. Permisos en la extensión de Chrome

En Chrome → extensión Claude → configuración de sitios: dejar **permitidos
siempre** `web.whatsapp.com` (WhatsApp Business / Web) y `app.licify.app` (Licify).
Mantener Chrome abierto y la pestaña de WhatsApp Web ya iniciada (sin minimizar).

## D. Prompt de la tarea

En la tarea programada del repaso, reemplazar el prompt por el de
`VIDRIA_REPASO_PROMPT_BLINDADO.md` (ya trae Licify y su carpeta).

## E. Verificación (una corrida manual)

1. Ejecutar el repaso una vez a mano.
2. Revisar: usó la pestaña de WhatsApp ya abierta, no abrió nuevas, cerró repetidas,
   no pidió permisos, dejó dudas en la Bandeja, envió un solo WhatsApp corto a
   Douglas y NO actualizó el dashboard (solo lo hace el repaso de las 5:30 p. m.).
