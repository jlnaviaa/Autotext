---
id: analisis_posop_pterigion
catalog: 05_analisis_diagnostico
title: "Análisis — Control posoperatorio de resección de pterigión con autoinjerto"
category: A
group: "Posoperatorio"
vars:
  - {"id":"ojo","label":"Ojo operado","type":"select","defaultValue":"ojo derecho","options":["ojo derecho","ojo izquierdo","ambos ojos"]}
  - {"id":"suturas","label":"Estado de suturas","type":"select","defaultValue":"Se retiran suturas conjuntivales sin complicaciones.","options":["Se retiran suturas conjuntivales sin complicaciones.","Suturas conjuntivales íntegras; se difiere retiro para próximo control.","Autoinjerto fijado con adhesivo tisular, sin suturas."]}
  - {"id":"control_oft","label":"Control por oftalmología","type":"select","defaultValue":"2 meses","options":["1 mes","2 meses","3 meses"]}
---
Análisis clínico: Paciente en posoperatorio de resección de pterigión con autoinjerto de conjuntiva en {{ojo}}, con evolución satisfactoria e injerto adecuadamente adherido. {{suturas}} Continúa el esquema posoperatorio ya prescrito y se programa control por oftalmología en {{control_oft}}.
