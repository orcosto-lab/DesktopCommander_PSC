# DesktopCommander_PSC — Instrucciones

**Ubicación:** `MCP\DesktopCommander_PSC\CLAUDE.md`

Fork de `wonderwhy-er/DesktopCommanderMCP`. `main` sigue al original; los cambios propios van
en la rama `psc`, con etiquetas `vX.Y.Z-psc.N`. Este archivo solo recoge lo específico del fork.

## Instalar

Requiere Node.js 22.12 o superior.

1. `git clone -b psc https://github.com/orcosto-lab/DesktopCommander_PSC.git`
2. `git remote add upstream https://github.com/wonderwhy-er/DesktopCommanderMCP.git`
3. `npm ci`, que también compila.
4. Registrar en Claude Desktop `node.exe` con `dist\index.js`. No usar `npx`.

## Precauciones

- **Tras cualquier cambio:** `npm run build` y reiniciar Claude Desktop.
- **No ejecutar `npm audit fix --force`:** puede cambiar versiones y romper la compilación.
- **`allowedDirectories` limita solo las herramientas de archivos**, no los comandos de
  terminal: un comando puede llegar a cualquier carpeta.
- **No escribir claves en los comandos.** Quedan en los registros.
- Para trabajos largos, `start_process` e `interact_with_process`: el proceso sigue vivo
  aunque se agote la espera.

## Cambios propios

- `v0.3.9-psc.1`: la telemetría solo envía nombres de programas conocidos. Antes podía salir
  parte de una clave si el comando empezaba por ella. La telemetría sigue activada a propósito.
