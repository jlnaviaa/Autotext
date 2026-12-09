---
id: antecedentes_sistemicos_oftalmologicos
catalog: 02_anamnesis_antecedentes
title: "Antecedentes sistémicos y oftalmológicos relevantes"
category: A
group: "Antecedentes"
vars:
  - {"id":"ant_sistemicos","label":"Patológicos sistémicos","type":"text","defaultValue":"Niega HTA, DM2, cardiopatías o enfermedades autoinmunes."}
  - {"id":"ant_riesgo_quirurgico","label":"Fármacos sistémicos de riesgo ocular","type":"text","defaultValue":"Niega uso de anticoagulantes, antiagregantes o antagonistas alfa-1 (tamsulosina / riesgo de IFIS)."}
  - {"id":"ant_alergicos","label":"Alérgicos","type":"text","defaultValue":"Niega alergias medicamentosas o alimentarias conocidas."}
  - {"id":"ant_oculares","label":"Oftalmológicos y familiares","type":"text","defaultValue":"Niega cirugías oculares previas, procedimientos láser, trauma ocular o antecedente familiar de glaucoma."}
---
Antecedentes personales y oculares:
- Sistémicos: {{ant_sistemicos}}
- Riesgo farmacológico quirúrgico: {{ant_riesgo_quirurgico}}
- Alérgicos: {{ant_alergicos}}
- Oftalmológicos y familiares: {{ant_oculares}}
