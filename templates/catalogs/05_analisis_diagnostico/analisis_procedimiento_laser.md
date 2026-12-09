---
id: analisis_procedimiento_laser
catalog: 05_analisis_diagnostico
title: "Análisis e indicación de procedimiento láser oftalmológico"
category: A
group: "Procedimientos láser"
vars:
  - {"id":"cie10_laser","label":"Diagnóstico CIE-10","type":"combobox","defaultValue":"H264 Opacidad de cápsula posterior (catarata secundaria)","options":["H264 Opacidad de cápsula posterior (catarata secundaria)","H402 Ángulo camerular estrecho / sospecha de cierre angular","H401 Glaucoma primario de ángulo abierto"]}
  - {"id":"tipo_laser_indicado","label":"Procedimiento láser","type":"combobox","defaultValue":"capsulotomía posterior con láser YAG","options":["capsulotomía posterior con láser YAG","iridotomía periférica con láser YAG","trabeculoplastia selectiva con láser (SLT)","iridoplastia periférica con láser"]}
  - {"id":"ojo_intervenido","label":"Ojo","type":"select","defaultValue":"ojo derecho","options":["ojo derecho","ojo izquierdo","ambos ojos"]}
---
Impresión diagnóstica: {{cie10_laser}} en {{ojo_intervenido}}.
Análisis clínico: Por correlación entre síntomas visuales y hallazgos biomicroscópicos, se indica realización ambulatoria de {{tipo_laser_indicado}} en {{ojo_intervenido}} para restablecer la transparencia del eje visual o la dinámica del humor acuoso.
