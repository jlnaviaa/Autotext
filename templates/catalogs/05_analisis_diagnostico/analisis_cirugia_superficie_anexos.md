---
id: analisis_cirugia_superficie_anexos
catalog: 05_analisis_diagnostico
title: "Análisis e indicación quirúrgica de pterigión / párpados / chalazión"
category: A
group: "Cirugía de superficie y anexos"
vars:
  - {"id":"dx_superficie","label":"Diagnóstico CIE-10","type":"select","defaultValue":"H110 Pterigión con compromiso del eje o inducción astigmática","options":["H110 Pterigión con compromiso del eje o inducción astigmática","H001 Chalazión persistente refractario a manejo conservador","H023 Dermatocalasia / blefarocalasia superior con compromiso funcional","H020 Entropión / ectropión involutivo sintomático"]}
  - {"id":"cirugia_superficie","label":"Cirugía indicada","type":"combobox","defaultValue":"resección de pterigión más plastia libre con autoinjerto conjuntival","options":["resección de pterigión más plastia libre con autoinjerto conjuntival","incisión, drenaje y curetaje de chalazión bajo anestesia local","blefaroplastia funcional superior","corrección quirúrgica de malposición palpebral"]}
  - {"id":"ojo_intervenido","label":"Ojo","type":"select","defaultValue":"ojo derecho","options":["ojo derecho","ojo izquierdo","ambos ojos"]}
---
Impresión diagnóstica: {{dx_superficie}} en {{ojo_intervenido}}.
Análisis clínico: Dada la persistencia sintomática y el compromiso anatómico o funcional, se indica manejo quirúrgico ambulatorio mediante {{cirugia_superficie}} en {{ojo_intervenido}}.
