# Actualizaciones de Pulse

La versión instalada aparece siempre abajo a la izquierda.

Desde 0.37.2 Pulse consulta GitHub al abrirse. Si encuentra una versión estable más reciente, la descarga, comprueba los archivos y prepara la copia de recuperación en segundo plano. Verás el progreso junto a la versión y los detalles en **Ajustes → Versiones**.

El juego se reinicia automáticamente al terminar la preparación en el menú, la biblioteca o los ajustes. Si estás jugando o editando un nivel, espera a que vuelvas. Si cierras Pulse durante la preparación, puede terminar la instalación sin volver a abrirse. Sin conexión puedes seguir jugando.

Si vienes de la **0.37.1** o de una versión anterior con actualizador, para este salto sigue vigente tu preferencia anterior. Si elegiste preguntar, acepta la descarga. Si elegiste el modo manual, búscala en **Ajustes → Versiones** y selecciona **Instalar al cerrar**. Cierra Pulse para completar la instalación. A partir de la 0.37.3 las siguientes actualizaciones se preparan automáticamente.

## Qué se conserva

El paquete de actualización solo contiene el programa, sus recursos incluidos y las guías/licencias. No contiene ni reemplaza `data`, tus canciones, niveles, skins personales, ajustes, biblioteca, puntuaciones, grabaciones de VS U, ejercicios guardados del entrenador o `override.cfg`.

El instalador verifica el tamaño, SHA-256, la firma y cada archivo. Guarda una copia de recuperación en .pulse-update dentro de la instalación. Si la sustitución falla, restaura los archivos anteriores. Si el primer arranque falla, el siguiente intenta recuperar la versión anterior.

Si Windows impide escribir, hay otro Pulse abierto o falta espacio, la actualización no se fuerza. Consulta **Ajustes → Versiones** y vuelve a intentarlo. Mantén el juego en una carpeta donde tu usuario pueda escribir.

## Descargas e historial

[Versiones de Pulse en GitHub](https://github.com/XhuzZombie/Pulse/releases).

- `Pulse-Windows.zip`: juego portátil completo. Descomprime toda la carpeta y abre `Pulse.exe`.
- `Pulse-Update-Windows.zip`: lo utiliza el actualizador; no es una instalación completa para una carpeta vacía.

Las versiones anteriores a **0.35.0** necesitan descargar manualmente una primera versión con actualizador. Las betas y versiones preliminares no se instalan por el canal estable.
