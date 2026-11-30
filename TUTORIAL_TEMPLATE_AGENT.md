# Tutorial Paso a Paso: `template-agent` (`-local` en LEGION + OpenClaw)

Guía práctica para crear y editar plantillas clínicas de **AutoText v12** usando el SLM local en **`LEGION`** (`192.168.0.212:11434`, 0 tokens cloud) o desde **OpenClaw WebUI** (`http://192.168.0.21:18799`).

---

## 0. Preparación Única en `LEGION` (Registrar `template-assistant`)

Verifica que Ollama esté corriendo en `LEGION` y crea el modelo especializado `template-assistant` (tarda ~2 s, usa `qwen2.5:7b` ya descargado):

```powershell
ollama create template-assistant -f \\NAS-760025.local\Desarrollo\Proyectos\SLM_local\Modelfile.template-assistant
```

Verifica que aparezca en la lista:
```powershell
(Invoke-RestMethod http://192.168.0.212:11434/api/tags).models.name | Select-String "template-assistant"
```

> **Modo offline (sin `LEGION`):** Si `LEGION` está apagado, `template_agent.py` cae automáticamente a heurística local de 0 tokens (o puedes forzarlo con `--no-slm`).

---

## 1. Modo A — CLI Interactivo en PowerShell (Crear una plantilla)

Ubícate en la carpeta de `Autotext`:
```powershell
Set-Location \\NAS-760025.local\Desarrollo\Proyectos\Autotext
```

### Paso 1.1 — Importar borrador (prueba segura con `--dry-run`)
Puedes importar desde un archivo `.txt`/`.md`/`.html`, una URL o texto pegado (`-`):

```powershell
# Desde archivo local/NAS (escribe solo en borradores_sites/ por --dry-run)
python .\template_agent.py --import .\borradores_sites\MI_BORRADOR.txt --name CONSULTA_PRUEBA --dry-run

# Desde URL (ej. Google Sites)
python .\template_agent.py --import "https://sites.google.com/view/jlnaviaa-md/consulta/plantillas" --name PLANTILLA_WEB --dry-run
```

### Paso 1.2 — Revisar, editar y elegir variables
`template_agent.py` analizará el texto combinando **diccionario global** (`web/variables_globales.json`) + **heurística** + **SLM `template-assistant` en `LEGION`**, y te mostrará una lista numerada:

```text
  1. {{agudeza_visual_od}} [text] "20/20"  (global)
  2. {{pio_od}} [number] "14"  (nueva)
  3. {{nombre_paciente}} [text] "Juan Perez"  (DATO PERSONAL, nueva)
```

En el prompt interactivo puedes escribir:
- **Elegir variables:** `1,2` o `1,3,5-7` o `all`
- **Editar una variable antes de elegir:**
  `edit 2 id=pio_od label="PIO OD (mmHg)" type=number default=14`
- **Salir sin guardar:** `q`

> **Política de Datos Personales (`web/politica_datos_personales.json`):**
> - En plantillas genéricas (`ADULTO`, `CONSENTIMIENTO`, `PEDIATRICO`, etc.), los campos marcados `DATO PERSONAL` **se bloquean/excluyen** automáticamente.
> - En recetas/recomendaciones (`RECETA`, `FORMULA`, `RECOMENDACION`), puedes incluirlos como variables en blanco (`--personal auto` lo detecta, o fuerza `--personal yes` / `--personal no`).

### Paso 1.3 — Generar en producción (`web/`)
Cuando la vista previa en `borradores_sites/<STEM>.html` se vea bien, repite el comando **sin `--dry-run`**:

```powershell
python .\template_agent.py --import .\borradores_sites\MI_BORRADOR.txt --name CONSULTA_GLAUCOMA
```

Salidas generadas en `Autotext\web\`:
- `<STEM>.html` (plantilla autocontenida 2 columnas OD/OI)
- `<STEM>.json` (solo las variables usadas en esa plantilla)
- `variables_globales.json` (actualizado con las variables nuevas)

---

## 2. Modo B — Desde OpenClaw WebUI (`http://192.168.0.21:18799`)

OpenClaw ejecuta `template-agent` en **2 pasos obligatorios** (nunca construye sin que tú apruebes las variables):

1. **En el chat de OpenClaw escribe:**
   > `Usa template-agent con este texto (o ruta NAS / URL): <pega el borrador o ruta>`
   OpenClaw corre `--analyze`, te muestra la lista numerada y te da un `SESSION_ID`.
2. **Responde en el chat:**
   > `Usa variables 1,2,4-6, cambia la 2 a type=textarea, nombre CONSULTA_GLAUCOMA, haz primero --dry-run`
   OpenClaw corre `--select <SESSION_ID> "1,2,4-6" --name CONSULTA_GLAUCOMA --edit "2 type=textarea" --dry-run` y te indica la ruta generada.

---

## 3. Editar Plantillas Existentes y Entrenar al Agente

1. **Editar variables en una sesión o plantilla:**
   - Vuelve a importar el `.txt` o `.html` con `template_agent.py --import <archivo> --name <STEM>` y usa `edit N id=... label=... type=... default=...` (tipos válidos: `text`, `textarea`, `number`, `date`, `select`).
   - O edita directamente en `Autotext_Final.html` y recompila con `python .\build_autotext.py`.
2. **Enseñar tus ediciones al SLM local (`--learn`):**
   ```powershell
   python .\template_assistant.py --learn
   ```
   Esto registra tus cambios en `training_memory/feedback_dataset.jsonl` y actualiza `SLM_local/Modelfile.template-assistant`. Luego refresca el modelo en `LEGION` con el comando de la sección 0.
3. **Publicación segura (GitHub Pages / Gitea):**
   - `template_agent.py` **nunca** hace `git push`.
   - Revisa el resultado con `pwsh -ExecutionPolicy Bypass -File .\test-quality.ps1` y publica usando la skill **`checkpoint`**.
