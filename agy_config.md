---
name: Autotext
description: Generador de Plantillas de Texto HTML Autocontenidas para documentacion clinica oftalmologica.
---

## Estado Actual (snapshot)
- **Fase**: produccion (v13 en main intacto; v14 con 123/123 catalogos M1-M5 + 9 filtros Google Sites + OpenClaw sincronizado en feature/react-v14)
- **Ultimo cambio**: 2026-12-10
- **Proximo paso**: Desacoplar AutoText v14 en nuevo proyecto independiente autotext_component (dejando v13 congelado en maintenance) y validar v14 en consulta real
- **Bloqueadores**: ninguno
- **Conversacion activa**: [753d6112](conversation://753d6112-56df-4330-9c90-444efe48ef35)

## Flujo de Trabajo
1. Usuario aporta borrador en `.txt` o edita en `Autotext_Final.html`.
2. Ejecutar `python build_autotext.py` (o `--from-txt archivo.txt`) para sincronizar `web/` y regenerar el portal `index.html`.
3. Verificar calidad con `pwsh -ExecutionPolicy Bypass -File .\test-quality.ps1`.
4. Guardar en `\\NAS-760025\Desarrollo\Proyectos\Autotext\` y publicar en Gitea / GitHub Pages.

> Para arquitectura detallada, variables clinicas e instrucciones de generacion:
> leer `CONTEXT.md` en este mismo directorio.
> Para historial de versiones (v1-v12):
> leer `CHANGELOG.md` en este mismo directorio.
