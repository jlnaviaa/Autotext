---
name: Autotext
description: Generador de Plantillas de Texto HTML Autocontenidas para documentacion clinica oftalmologica.
---

## Estado Actual (snapshot)
- **Fase**: produccion (AutoText v13 Compositor Modular publicado)
- **Ultimo cambio**: 2026-11-30
- **Proximo paso**: Actualizar TEMPLATE_AGENT.md para que OpenClaw (qwen2.5:14b) edite solo .md/.json (<2 KB) y migrar plantillas clásicas restantes a componentes vivos
- **Bloqueadores**: ninguno
- **Conversacion activa**: [bb9af906](conversation://bb9af906-393d-4dad-b815-43d0038a35e0)

## Flujo de Trabajo
1. Usuario aporta borrador en `.txt` o edita en `Autotext_Final.html`.
2. Ejecutar `python build_autotext.py` (o `--from-txt archivo.txt`) para sincronizar `web/` y regenerar el portal `index.html`.
3. Verificar calidad con `pwsh -ExecutionPolicy Bypass -File .\test-quality.ps1`.
4. Guardar en `\\NAS-760025\Desarrollo\Proyectos\Autotext\` y publicar en Gitea / GitHub Pages.

> Para arquitectura detallada, variables clinicas e instrucciones de generacion:
> leer `CONTEXT.md` en este mismo directorio.
> Para historial de versiones (v1-v12):
> leer `CHANGELOG.md` en este mismo directorio.
