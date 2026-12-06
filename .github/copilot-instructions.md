# Reglas para `ludev-emu-toolkit`

Estas reglas son obligatorias para cambios en este repositorio.

## Contexto

- Toolkit local para Windows PowerShell y `cmd` que administra el emulador Android.
- Ruta oficial: `D:\Proyectos\cmd\ludev-emu-toolkit`.
- Antes de modificar, leer `README.md` y preservar la sintaxis documentada de `emu`.

## Implementación

- Mantener compatibilidad entre `emu.cmd` y `android-tools.ps1`.
- No introducir dependencias innecesarias; preferir comandos estándar de Windows, Android SDK y PowerShell.
- Los diagnósticos deben mostrar la causa y el comando de recuperación sin ocultar fallos.
- Validar rutas, disponibilidad de `adb` y `emulator.exe` antes de ejecutar acciones.
- Preservar nombres de AVD y acciones existentes; agregar aliases solo si están documentados.

## Seguridad operativa

- `stop` debe intentar cierre elegante antes de terminar procesos.
- Operaciones que terminan procesos deben limitarse a procesos identificados del emulador/ADB.
- No matar procesos globalmente por nombre desde instrucciones del asistente.
- No modificar PATH o perfil de PowerShell sin informar exactamente el cambio.

## Validación

- Probar al menos: `emu doctor`, `emu list` o `emu status`, según el alcance del cambio.
- Para cambios de arranque o cierre, verificar el flujo `run -> status -> stop`.
- Usar Windows y PowerShell; no reemplazar la lógica con herramientas Unix específicas.

## Documentación

- Actualizar `README.md` cuando cambie una acción, alias, parámetro o requisito.
- Mantener ejemplos con rutas de Windows y flujo de recuperación.
