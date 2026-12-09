---
id: analisis_cirugia_catarata_lio
catalog: 05_analisis_diagnostico
title: "Análisis e indicación de cirugía de catarata (con LIO editable)"
category: A
group: "Cirugía de catarata"
vars:
  - {"id":"cie10_catarata","label":"Diagnóstico CIE-10","type":"select","defaultValue":"H251 Catarata senil nuclear","options":["H251 Catarata senil nuclear","H250 Catarata senil incipiente / evolutiva","H259 Catarata senil no especificada","H269 Catarata no especificada"]}
  - {"id":"ojo_intervenido","label":"Ojo","type":"select","defaultValue":"ojo derecho","options":["ojo derecho","ojo izquierdo","ambos ojos"]}
  - {"id":"lente_intraocular","label":"Tipo o referencia de LIO (editable)","type":"combobox","defaultValue":"monofocal asférica plegable de una pieza","options":["monofocal asférica plegable de una pieza","monofocal tórica plegable","de rango extendido (EDOF)","de rango extendido (EDOF) tórica","trifocal difractiva","trifocal tórica","acrílica de tres piezas en surco ciliar","rígida de PMMA de tres piezas"]}
  - {"id":"pronostico_visual","label":"Pronóstico visual","type":"select","defaultValue":"favorable sujeto al estado macular y del nervio óptico","options":["favorable sujeto al estado macular y del nervio óptico","reservado por comorbilidad ocular asociada","reservado por densidad avanzada de catarata"]}
---
Impresión diagnóstica: {{cie10_catarata}} en {{ojo_intervenido}}.
Análisis clínico: Paciente con opacidad cristaliniana sintomática que compromete la calidad visual funcional para sus actividades cotidianas. Se indica manejo quirúrgico mediante facoemulsificación de catarata más implante de lente intraocular (LIO) {{lente_intraocular}} en {{ojo_intervenido}}, con pronóstico visual {{pronostico_visual}}.
