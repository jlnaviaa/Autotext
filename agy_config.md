---
name: Autotext
description: Generador de Plantillas de Texto HTML Autocontenidas para documentacion clinica oftalmologica.
---

## Estado Actual (snapshot)
- **Fase**: produccion (v13 en main intacto; v14 con 14 catalogos + LIO editable + marca de agua OK en feature/react-v14)
- **Ultimo cambio**: 2026-12-08
- **Proximo paso**: Validar AutoText v14 en consulta real y ampliar fichas .md (<2 KB) curadas por OpenClaw (:18799 -> LEGION :11434)
- **Bloqueadores**: ninguno
- **Conversacion activa**: [c2a2c10a](conversation://c2a2c10a-1f9e-4d98-bbf4-f58bde8b9b87)

## Flujo de Trabajo
1. Usuario aporta borrador en `.txt` o edita en `Autotext_Final.html`.
2. Ejecutar `python build_autotext.py` (o `--from-txt archivo.txt`) para sincronizar `web/` y regenerar el portal `index.html`.
3. Verificar calidad con `pwsh -ExecutionPolicy Bypass -File .\test-quality.ps1`.
4. Guardar en `\\NAS-760025\Desarrollo\Proyectos\Autotext\` y publicar en Gitea / GitHub Pages.

> Para arquitectura detallada, variables clinicas e instrucciones de generacion:
> leer `CONTEXT.md` en este mismo directorio.
> Para historial de versiones (v1-v12):
> leer `CHANGELOG.md` en este mismo directorio.
