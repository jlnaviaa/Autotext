---
name: Autotext
description: Generador de Plantillas de Texto HTML Autocontenidas para documentacion clinica oftalmologica.
---

## Estado Actual (snapshot)
- **Fase**: maintenance (v13 congelado intacto en main; desarrollo v14/catalogos/OpenClaw migrado a `autotext_component`)
- **Ultimo cambio**: 2026-12-14
- **Proximo paso**: Solo correcciones criticas de mantenimiento en v13; nuevas funciones van en `autotext_component`
- **Bloqueadores**: ninguno
- **Conversacion activa**: [74722537](conversation://74722537-908d-4284-ba44-49307c5eb0d4)

## Flujo de Trabajo
1. Usuario aporta borrador en `.txt` o edita en `Autotext_Final.html`.
2. Ejecutar `python build_autotext.py` (o `--from-txt archivo.txt`) para sincronizar `web/` y regenerar el portal `index.html`.
3. Verificar calidad con `pwsh -ExecutionPolicy Bypass -File .\test-quality.ps1`.
4. Guardar en `\\NAS-760025\Desarrollo\Proyectos\Autotext\` y publicar en Gitea / GitHub Pages.

> Para arquitectura detallada, variables clinicas e instrucciones de generacion:
> leer `CONTEXT.md` en este mismo directorio.
> Para historial de versiones (v1-v12):
> leer `CHANGELOG.md` en este mismo directorio.
