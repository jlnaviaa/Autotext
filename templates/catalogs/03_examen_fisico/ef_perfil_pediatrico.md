---
id: ef_perfil_pediatrico
catalog: 03_examen_fisico
title: "Examen físico oftalmológico — Pediátrico / Escolar"
category: A
group: "Perfiles por edad"
vars:
  - {"id":"av_ped_od","label":"AV OD (optotipos)","type":"text","defaultValue":"20/20"}
  - {"id":"av_ped_oi","label":"AV OI (optotipos)","type":"text","defaultValue":"20/20"}
  - {"id":"cover_test_ped","label":"Cover test lejos/cerca y estereopsis","type":"text","defaultValue":"Ortoforia lejos y cerca, MOE completos sin endotropía ni exotropía."}
  - {"id":"cicloplejia_ped","label":"Refracción ciclopléjica OD / OI","type":"text","defaultValue":"OD +0.75 esfera / OI +0.75 esfera."}
  - {"id":"bio_fondo_ped","label":"Biomicroscopía y fondo de ojo AO","type":"text","defaultValue":"Segmento anterior sano, cristalinos transparentes, papilas excavación 0.2, máculas y periferia normales."}
---
Examen oftalmológico pediátrico:
- Agudeza visual: OD {{av_ped_od}}, OI {{av_ped_oi}}.
- Alineación y motilidad: {{cover_test_ped}}
- Refracción: {{cicloplejia_ped}}
- Segmento anterior y fondo de ojo: {{bio_fondo_ped}}
