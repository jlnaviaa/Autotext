---
name: Autotext
description: Generador de Plantillas de Texto HTML Autocontenidas para documentacion clinica oftalmologica.
---

## Estado Actual (snapshot)
- **Fase**: produccion (piloto modular v13 activo)
- **Ultimo cambio**: 2026-11-30
- **Proximo paso**: Usar md_convert sobre Google Sites (patologia, convenios, medicamentos, recomendaciones) y construir Compositor Modular v13 con 3 flujos (EHR, Entrega Externa con selectores de procedimiento y patología, y Descripción Quirúrgica)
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
