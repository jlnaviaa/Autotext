---
name: Autotext
description: Generador de Plantillas de Texto HTML Autocontenidas para documentacion clinica oftalmologica.
---

## Estado Actual (snapshot)
- **Fase**: produccion (v13 activo en main; plan v14 React+PWA aprobado para rama feature/react-v14)
- **Ultimo cambio**: 2026-12-06
- **Proximo paso**: Crear tag v13-stable, rama feature/react-v14 en C:\Desarrollo\Autotext-v14 y construir MVP React + CSS Modules + PWA Offline (GitHub Pages + S3)
- **Bloqueadores**: ninguno
- **Conversacion activa**: [795daf54](conversation://795daf54-acbc-456c-9fdf-e979879e82fd)

## Flujo de Trabajo
1. Usuario aporta borrador en `.txt` o edita en `Autotext_Final.html`.
2. Ejecutar `python build_autotext.py` (o `--from-txt archivo.txt`) para sincronizar `web/` y regenerar el portal `index.html`.
3. Verificar calidad con `pwsh -ExecutionPolicy Bypass -File .\test-quality.ps1`.
4. Guardar en `\\NAS-760025\Desarrollo\Proyectos\Autotext\` y publicar en Gitea / GitHub Pages.

> Para arquitectura detallada, variables clinicas e instrucciones de generacion:
> leer `CONTEXT.md` en este mismo directorio.
> Para historial de versiones (v1-v12):
> leer `CHANGELOG.md` en este mismo directorio.
