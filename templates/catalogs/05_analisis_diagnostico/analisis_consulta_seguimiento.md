---
id: analisis_consulta_seguimiento
catalog: 05_analisis_diagnostico
title: "Análisis clínico general de consulta externa / seguimiento"
category: A
group: "Consulta externa"
vars:
  - {"id":"diagnostico_principal","label":"Impresión diagnóstica CIE-10","type":"combobox","defaultValue":"H401 Glaucoma primario de ángulo abierto","options":["H010 Blefaritis anterior y disfunción de glándulas de Meibomio","H110 Pterigión nasal","H118 Síndrome de disfunción lagrimal (ojo seco)","H401 Glaucoma primario de ángulo abierto","H353 Degeneración macular relacionada con la edad (DMRE)","H438 Desprendimiento de vítreo posterior sin desgarro"]}
  - {"id":"lateralidad","label":"Lateralidad","type":"select","defaultValue":"ambos ojos","options":["ojo derecho","ojo izquierdo","ambos ojos"]}
  - {"id":"conducta_clinica","label":"Juicio clínico y conducta","type":"textarea","defaultValue":"Cuadro clínico estable con adecuada respuesta al manejo instaurado y PIO dentro de meta terapéutica; se mantiene vigilancia periódica."}
---
Impresión diagnóstica: {{diagnostico_principal}} en {{lateralidad}}.
Análisis clínico: {{conducta_clinica}}
