# HARDSHIAF D2.4.0 — Evidencia pública

**Estado:** `HARDSHIAF D2.4.0 — COMPLETE PRODUCT REDESIGN — PREMIUM DESKTOP EXPERIENCE — SIMPLIFIED NAVIGATION — TABBED WORKSPACES — OPENCODE WORKFLOW — UNIFIED DISCORD CONTROL CENTER — ADAPTIVE MIND — PORTABLE DISTRIBUTION.`
`PRODUCTION CHANGES NOT AUTHORIZED.`

Este repositorio contiene **solo evidencia binaria pública** de la entrega local HARDSHIAF D2.4.0:

| Carpeta | Contenido | Cantidad |
|---|---|---|
| `screenshots/` | Capturas reales de la app: Inicio, Workspace (vacío, conversación real, multipestañas, selectores, explorador, terminales, proyectos), Discord (6 pestañas + subpestañas), Mind, Ajustes (7 categorías), toast; en 1920x1080, 1600x900, 1366x768 y DPI 125 %/150 % | 67 PNG |
| `before_after/` | Comparativas lado a lado D2.3.1 → D2.4.0 (1600x900) | 12 PNG |
| `docs/` | Guía de usuario, instalación, resumen ejecutivo, pruebas y evidencia, informe visual y estado de funciones (PDF) | 6 PDF |
| `resources/` | Logo original, icono, recursos de marca HARDSHIAF | 7 archivos |

Las capturas se generaron con la plataforma Qt `windows` real, en un **perfil QA aislado** (`HARDSHIAF_WORKSPACE_HOME` temporal), con sesiones reales de OpenCode. La conversación de ejemplo usa la sesión real de verificación D2.4.0. No contienen credenciales ni el perfil real.

## Código, documentación y manifiesto

El código fuente completo, la documentación (`docs/D2_4_0_*.md`), los scripts de prueba y publicación, el manifiesto SHA-256 (`D2_4_0_SHA256_MANIFEST.txt`), la verificación de publicación y los índices están en el **Gist secreto** de la entrega:

- <https://gist.github.com/lowkeyestuardo/2dac9ec6a66c7160b76548e4eb775da6>

Empieza por `D2_4_0_README_START_HERE.md` dentro del Gist. El Gist incluye `D2_4_0_GIST_PUBLICATION_INDEX.txt` (mapa nombre plano → ruta original) y `D2_4_0_GIST_EXACT_BYTES_RECOVERY.json` (recuperación exacta de los archivos CRLF normalizados a LF por GitHub).

## Verificación

- **76 pruebas pasan** (69 suite principal D2.4.0 + 7 lado bot con venv D2.3.1), 0 fallos.
- **OpenCode real 23/23 checks** contra OpenCode v2.6.2: sesión real, archivo `saludo_d240.txt` = `HOLA_D240`, continuación, preferencia propuesta/confirmada y Mind sin duplicar.
- **162 capturas reales** en 6 casos de resolución/DPI (27 por caso); 12 comparativas.
- **Portable verificado externamente** (`ok: true`): escaneo estático limpio, `--diagnose`, smoke, restauración de última sección, acceso directo, ejecución real, copia y perfil real intactos.
- Los archivos de este repositorio se publican byte a byte desde el staging congelado; sus SHA-256 están en `D2_4_0_VALIDATION/SHA256_MANIFEST.txt` y en la verificación de publicación del Gist.
- No se publica: `.env`, tokens, contraseñas, claves privadas, bases de datos reales, `settings.json` real, backups, perfiles QA ni `Hardshiaf.exe`.

## Ejecutable portable

`Hardshiaf.exe` D2.4.0 (56,107,066 bytes, SHA-256 `b6f0d6985c8489ce8d89cdf2d4ce83927c16b36ee30f40bc481521351c9b9949`) se entrega en el paquete local `D2_4_0_DEVELOPMENT/portable_dist/Hardshiaf/` y en `Hardshiaf_D2.4.0_portable.zip` (57,614,379 bytes, SHA-256 `234b7233920f1f1af83af8b3a3b3816e60fac570fd0fdf560b30a905a1ddeb31`). El `.exe` no se publica como Release de GitHub por el límite de 5 MiB por transferencia de la herramienta de navegador y la ausencia de `gh`/token; el intento real se documenta en el Gist (`evidence/exe_publication_attempt.json`). Puede reconstruirse desde el código del Gist siguiendo `D2_4_0_INSTALL.md`.

## Limitaciones declaradas

- Discord real y VPS SSH no se verificaron en este entorno (faltan token de bot de desarrollo/servidor privado y credenciales SSH; no se usó el `.env` de producción).
- Diff/revert de OpenCode sin git devuelve diff vacío (limitación heredada).
- Las pruebas DPI 125 %/150 % usaron `QT_SCALE_FACTOR` en procesos aislados sobre una pantalla física al 100 %.

## Enlaces rápidos

- Capturas: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.4.0-Evidence/tree/main/screenshots>
- Comparativas antes/después: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.4.0-Evidence/tree/main/before_after>
- Guía de usuario PDF: <https://raw.githubusercontent.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.4.0-Evidence/main/docs/D2_4_0_USER_GUIDE.pdf>
- Recursos: <https://github.com/lowkeyestuardo/Hardshiaf-AI-Workspace-D2.4.0-Evidence/tree/main/resources>

`HARDSHIAF D2.4.0 — COMPLETE PRODUCT REDESIGN — PREMIUM DESKTOP EXPERIENCE — SIMPLIFIED NAVIGATION — TABBED WORKSPACES — OPENCODE WORKFLOW — UNIFIED DISCORD CONTROL CENTER — ADAPTIVE MIND — PORTABLE DISTRIBUTION.`
`PRODUCTION CHANGES NOT AUTHORIZED.`
